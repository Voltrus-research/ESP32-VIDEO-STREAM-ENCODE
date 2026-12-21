![gif_0](Untitled-2.jpg)
# ESP32 Video Stream Encode

An ESP-IDF application component that receives a continuous stream of raw monochrome display frames over HTTP and renders them across two 128×64 SSD1306 OLED displays.

Each 2048-byte frame is split into two 1024-byte halves:

- bytes `0–1023`: left display
- bytes `1024–2047`: right display

This creates a combined 256×64 pixel display surface when both panels are arranged side by side.

![gif_1](8c8373d3-d160-4703-845e-6ac8856cecfe.gif)

## Features

- Streams raw frames from an HTTP endpoint
- Displays frames on two SSD1306 OLED panels
- Uses independent I2C buses for reliable panel access
- Waits for Wi-Fi DHCP before connecting to the stream
- Automatically reconnects after HTTP or network failures
- Logs received frame rate once per second

## Hardware

### Required parts

- ESP32 development board with ESP-IDF support
- 2× SSD1306 128×64 I2C OLED displays
- 6 jumper wires or suitable I2C wiring
- 3.3 V power supply

### Default wiring

| ESP32 signal | Display 1 | Display 2 |
|---|---|---|
| GPIO 8 | SDA | — |
| GPIO 9 | SCL | — |
| GPIO 13 | — | SDA |
| GPIO 14 | — | SCL |
| 3.3 V | VCC | VCC |
| GND | GND | GND |

Both displays must use I2C address `0x3C`. Change `ADDR_1` or `ADDR_2` in `main.c` if your panels use a different address.

> [!NOTE]
> The ESP32 pins above are configurable in `main.c`. Do not use 5 V on the OLED VCC pin unless your display module explicitly supports it.

## Frame format

The stream URL in `main.c` uses this fixed format:

```text
http://<STREAM_HOST>:8000/raw
```

The HTTP server must send frames as a continuous response in 2048-byte chunks. The ESP32 reads exactly 2048 bytes for every frame, where each frame is the SSD1306 framebuffer format: 128 columns × 64 pixels, organized into 8 horizontal pages of 8 pixels.

Each 1024-byte half represents one 128×64 display. The byte layout is still a 128-column framebuffer; it is not an RGB or JPEG format. Both panels should receive the same SSD1306 page-major organization used by standard SSD1306 libraries.

## Configuration

Edit the constants near the top of `main.c`:

```c
#define STREAM_HOST    "YOUR_IP_ADDRESS"
#define STREAM_URL     "http://" STREAM_HOST ":8000/raw"

#define WIFI_SSID      "YOUR_WIFI_SSID"
#define WIFI_PASS      "YOUR_WIFI_PASSWORD"
```

The following values control the hardware:

```c
#define SDA_PIN_1      8
#define SCL_PIN_1      9
#define ADDR_1         0x3C

#define SDA_PIN_2      13
#define SCL_PIN_2      14
#define ADDR_2         0x3C

#define FRAME_BYTES    2048
#define RECONNECT_MS   2000
```

Use Wi-Fi credentials for a 2.4 GHz network that your ESP32 can reach. Ensure the stream host is reachable from the ESP32 over the local network.

## ESP-IDF setup

This repository is structured as an ESP-IDF component. Add it to an ESP-IDF project under a component directory, such as:

```text
your-project/
├── CMakeLists.txt
└── components/
    └── esp32-video-stream/
        ├── CMakeLists.txt
        └── main.c
```

With ESP-IDF installed and exported, build and flash from the top-level ESP-IDF project:

```bash
idf.py set-target esp32
idf.py menuconfig
idf.py build
idf.py -p /dev/ttyUSB0 flash monitor
```

The serial port may differ by platform, for example `COM3` on Windows or `/dev/cu.usbserial-*` on macOS.

The component requires the ESP-IDF Wi-Fi, HTTP client, I2C master, NVS, and FreeRTOS APIs. It is intended for ESP-IDF 5.x because it uses the newer `i2c_master_*` API.

## Running a stream server

The server must continuously provide exactly 2048 bytes per frame at `/raw`. A minimal Python example can stream a pre-generated raw frame repeatedly:

```python
from http.server import BaseHTTPRequestHandler, HTTPServer

FRAME = bytes(2048)  # Replace this with your 2048-byte framebuffer.


class StreamHandler(BaseHTTPRequestHandler):
    def do_GET(self):
        if self.path != "/raw":
            self.send_error(404)
            return

        self.send_response(200)
        self.send_header("Content-Type", "application/octet-stream")
        self.send_header("Cache-Control", "no-store")
        self.end_headers()

        try:
            while True:
                self.wfile.write(FRAME)
                self.wfile.flush()
        except (BrokenPipeError, ConnectionResetError):
            pass


HTTPServer(("0.0.0.0", 8000), StreamHandler).serve_forever()
```

Run it on the computer reachable from the ESP32:

```bash
python3 stream_server.py
```

For your source frames, generate or convert each image to monochrome SSD1306 page-major data, split it into 1024-byte halves, and concatenate the halves into the 2048-byte response.

## Troubleshooting

### Wi-Fi connection failures

- Confirm the SSID and password in `main.c`
- Confirm the network is 2.4 GHz
- Check that the ESP32 has line-of-sight and adequate power
- Monitor the serial output for DHCP and network errors

### HTTP connection failures

- Make sure `<STREAM_HOST>` is reachable from the ESP32
- Verify that `/raw` is available on port `8000`
- Check firewall rules on the stream host
- Test the stream host with another device on the same network

### A display stays blank

- Verify SDA, SCL, VCC, and GND connections
- Confirm both displays use address `0x3C`
- Check that no I2C bus collision is present
- Try a slower I2C speed if the wiring is long or noisy

### Short or unstable reads

- The server must keep `/raw` open and provide data continuously
- Do not send JPEG, PNG, RGB, or newline-delimited image data
- Each frame must be exactly 2048 bytes
- The ESP32 reconnects automatically after a short read

## Project structure

```text
.
├── CMakeLists.txt  ESP-IDF component registration
├── LICENSE         MIT license
├── README.md       Project documentation
└── main.c          Wi-Fi, I2C, OLED, and HTTP stream implementation
```

## License

This project is licensed under the [MIT License](LICENSE).
