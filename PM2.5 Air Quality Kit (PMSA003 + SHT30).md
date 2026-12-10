### PM2.5 Air Quality Kit (PMSA003 + SHT30)

https://shop.m5stack.com/products/pm2-5-air-quality-kit-pmsa003-sht30

Also sold as the PM2.5 Air Quality Kit-SHT30 (K023-B). It's a Basic controller (ESP32) stacked on the Module Air Quality (PMSA003) and the Base BTC (SHT30). This is a complete config: PM1, PM2.5 and PM10 (both calibrations), the six particle counts, an air quality index, temperature, humidity and VPD, plus the screen, the backlight, all three buttons, the speaker and the PMSA003's sleep pin.

We take a rolling average of the last 60s particulate matter readings and update it every 20s on device just to smooth things out a little bit, though this can easily be removed if you want more up-to-date details

![image](https://github.com/Chill-Division/M5Stack-ESPHome/assets/162461/8e2ebe1a-d089-4055-9f8b-a91212942f83)

![PM2.5 Air Quality Kit screens: overview, particles and status](images/pm25-air-quality-kit-screens.png)

The three screens with typical readings: overview, particles and status. This is a render of the config's own fonts and layout rather than a photo, so the real screen may look slightly different.

NOTE: If you try enabling bluetooth_proxy on this then the WiFi will stop working. If you're having troubles with getting it online, try removing that.

<b>NOTE:</b> Needs ESPHome 2026.11 or newer. It expects <code>wifi_ssid</code>, <code>wifi_password</code> and <code>api_encryption_key</code> in your <code>secrets.yaml</code>. If you created the device in the ESPHome dashboard, you can paste the encryption key it generated in place of the <code>!secret</code>.

For the first flash over USB, plug into the USB-C port on the Basic (the top part). The USB-C ports on the Module Air Quality and the Base BTC only supply power.

- Button A and Button C flip between three screens: an overview, the particle details and status (network, Home Assistant, PM sensor and uptime). Button B turns the backlight on and off
- The backlight is also a light in Home Assistant, so an automation can turn the screen off when a flowering room goes dark
- The PM sensor switch puts the PMSA003 to sleep through its SET pin (GPIO13). The fan and laser stop, which saves wear on the sensor. The PM readings go to unknown about a minute later, and take about 30 seconds to settle once it's back on
- Air quality index is the US EPA index (0 to 500), worked out on the device from PM2.5 and PM10. The overview screen shows its category in the EPA colours
- Home Assistant can play a tune or an alarm on the speaker with the <code>esphome.m5stack_pm25_kit_play_rtttl</code> action. It takes an RTTTL string, like the one the Beep button plays
- The temperature can read a little high because the electronics above the SHT30 warm the case. Check it against another thermometer and add an <code>offset</code> filter under <code>temperature:</code> if needed
- There's no battery in this stack (the Module Air Quality and Base BTC take the place of the Basic's battery bottom), so keep it on USB power
- Port A (the red Grove port on the Basic) shares the I2C bus with the SHT30 (SDA GPIO21, SCL GPIO22), so you can plug in more I2C units

<pre>
substitutions:
  name: m5stack-pm25-kit
  friendly_name: M5Stack PM2.5 Kit

esphome:
  name: ${name}
  friendly_name: ${friendly_name}
  min_version: 2026.11.0

esp32:
  variant: esp32
  flash_size: 16MB
  framework:
    type: esp-idf

logger:

api:
  id: kit_api
  encryption:
    key: !secret api_encryption_key
  actions:
    # Lets Home Assistant play any RTTTL tune on the speaker
    # With the name above the action is esphome.m5stack_pm25_kit_play_rtttl
    - action: play_rtttl
      variables:
        song_str: string
      then:
        - rtttl.play:
            rtttl: !lambda 'return song_str;'

ota:
  - platform: esphome
    # Uses the api key above to secure OTA updates
    encryption:

wifi:
  id: kit_wifi
  ssid: !secret wifi_ssid
  password: !secret wifi_password
  ap: {}

captive_portal:

# Internal I2C bus with the SHT30 in the Base BTC (0x44) and the Basic's IP5306 power chip (0x75)
# Port A (the red Grove port on the Basic) is on this bus too, so you can plug in more I2C units
i2c:
  sda: GPIO21
  scl: GPIO22
  scan: true
  frequency: 200kHz

# PMSA003 in the Module Air Quality
uart:
  rx_pin: GPIO16
  tx_pin: GPIO17
  baud_rate: 9600

# LCD
spi:
  clk_pin: GPIO18
  mosi_pin: GPIO23

# Clock for the screen
time:
  - platform: homeassistant
    id: ha_time

sensor:
  # PMSA003 particulate matter sensor
  # The sensor sends a new frame every 0.2 to 0.8 seconds, so every reading is smoothed.
  # The filters average everything it sends over 20 seconds, then publish a rolling average of the
  # last three of those. That's a 60 second average, updated every 20 seconds.
  # If nothing arrives for a minute (sensor asleep or unplugged) the reading goes to unknown, not a stale value.
  # Remove the filters if you want every raw reading.
  - platform: pmsx003
    type: PMSX003
    # PM1, PM2.5 and PM10 in µg/m³ (the sensor's atmospheric environment values)
    pm_1_0:
      name: "PM1"
      id: pm_1_0
      filters: &amp;pm_filters
        - throttle_average: 20s
        - sliding_window_moving_average:
            window_size: 3
            send_every: 1
        - timeout: 60s
    pm_2_5:
      name: "PM2.5"
      id: pm_2_5
      filters: *pm_filters
    pm_10_0:
      name: "PM10"
      id: pm_10_0
      filters: *pm_filters
    # The same three with the sensor's standard particle (CF=1) calibration, for comparing with other monitors
    pm_1_0_std:
      name: "PM1 (CF=1)"
      id: pm_1_0_std
      entity_category: diagnostic
      filters: *pm_filters
    pm_2_5_std:
      name: "PM2.5 (CF=1)"
      id: pm_2_5_std
      entity_category: diagnostic
      filters: *pm_filters
    pm_10_0_std:
      name: "PM10 (CF=1)"
      id: pm_10_0_std
      entity_category: diagnostic
      filters: *pm_filters
    # Number of particles bigger than each size in 0.1 L of air
    pm_0_3um:
      name: "Particles &gt; 0.3 µm"
      id: particles_0_3
      filters: *pm_filters
    pm_0_5um:
      name: "Particles &gt; 0.5 µm"
      id: particles_0_5
      filters: *pm_filters
    pm_1_0um:
      name: "Particles &gt; 1.0 µm"
      id: particles_1_0
      filters: *pm_filters
    pm_2_5um:
      name: "Particles &gt; 2.5 µm"
      id: particles_2_5
      filters: *pm_filters
    pm_5_0um:
      name: "Particles &gt; 5.0 µm"
      id: particles_5_0
      filters: *pm_filters
    pm_10_0um:
      name: "Particles &gt; 10 µm"
      id: particles_10
      filters: *pm_filters

  # US EPA Air Quality Index (0 to 500), worked out from the smoothed PM2.5 and PM10
  - platform: aqi
    name: "Air quality index"
    id: aqi_index
    pm_2_5: pm_2_5
    pm_10_0: pm_10_0
    calculation_type: AQI
    filters:
      - timeout: 60s

  # SHT30 temperature and humidity sensor in the Base BTC
  - platform: sht3xd
    address: 0x44
    update_interval: 10s
    temperature:
      name: "Temperature"
      id: temperature
    humidity:
      name: "Humidity"
      id: humidity

  - platform: template
    name: "VPD"
    icon: "mdi:gauge"
    id: vpd
    lambda: |-
          return (((100 - id(humidity).state) / 100.0) * (0.6108 * exp((17.27 * id(temperature).state) / (id(temperature).state + 237.3))));
    update_interval: 10s
    unit_of_measurement: kPa
    accuracy_decimals: 2
    state_class: measurement
    filters:
      - filter_out: nan

  - platform: wifi_signal # Reports the WiFi signal strength/RSSI in dB
    name: "WiFi signal dB"
    id: wifi_signal_db
    update_interval: 60s
    entity_category: "diagnostic"
  - platform: copy # Reports the WiFi signal strength in %
    source_id: wifi_signal_db
    name: "WiFi signal percent"
    id: wifi_signal_pc
    filters:
      - lambda: return min(max(2 * (x + 100.0), 0.0), 100.0);
    unit_of_measurement: "%"
    # A percentage isn't a signal strength in dB, so don't copy that device class
    device_class: ""
    entity_category: "diagnostic"
  - platform: uptime
    name: "Uptime"
    id: uptime_sec

text_sensor:
  - platform: wifi_info
    ip_address:
      name: "IP address"
      id: kit_ip
    ssid:
      name: "Connected SSID"
      id: kit_ssid
  - platform: version
    name: "ESPHome version"

switch:
  # The PMSA003's SET pin. On = running, off = asleep (fan and laser off, no PM readings)
  # After waking it takes about 30 seconds for the readings to settle
  - platform: gpio
    id: pm_power
    name: "PM sensor"
    icon: "mdi:fan"
    pin: GPIO13
    restore_mode: RESTORE_DEFAULT_ON

output:
  # LCD backlight
  - platform: ledc
    id: backlight_pwm
    pin: GPIO32
  # Speaker. Channel 2 gives it its own LEDC timer, so beeps don't change the backlight's PWM
  - platform: ledc
    id: speaker_pwm
    pin: GPIO25
    channel: 2

rtttl:
  id: speaker
  output: speaker_pwm

light:
  - platform: monochromatic
    name: "Display backlight"
    id: back_light
    output: backlight_pwm
    restore_mode: RESTORE_DEFAULT_ON

button:
  - platform: template
    name: "Beep"
    icon: "mdi:bullhorn"
    on_press:
      - rtttl.play: "beep:d=16,o=6,b=120:e,p,e"
  - platform: restart
    name: "Restart"

# Button A = previous screen, Button B = backlight on and off, Button C = next screen
binary_sensor:
  - platform: gpio
    id: button_a
    name: "Button A"
    pin:
      number: GPIO39
      inverted: true
    filters:
      # Debounce. It also hides the short glitches GPIO39 gets when the ESP32's WiFi changes power state
      - delayed_on: 20ms
    on_press:
      - display.page.show_previous: lcd
      - component.update: lcd
  - platform: gpio
    id: button_b
    name: "Button B"
    pin:
      number: GPIO38
      inverted: true
    filters:
      - delayed_on: 20ms
    on_press:
      - light.toggle: back_light
  - platform: gpio
    id: button_c
    name: "Button C"
    pin:
      number: GPIO37
      inverted: true
    filters:
      - delayed_on: 20ms
    on_press:
      - display.page.show_next: lcd
      - component.update: lcd

font:
  - file: "gfonts://Roboto@500"
    id: font_row
    size: 20
    bpp: 4
    glyphsets: [GF_Latin_Kernel]
    glyphs: ["µ³"]
  - file: "gfonts://Roboto@400"
    id: font_small
    size: 16
    bpp: 4
    glyphsets: [GF_Latin_Kernel]
    glyphs: ["µ³"]

color:
  - id: blue
    hex: "0000FF"
  - id: white
    hex: "FFFFFF"
  - id: grey
    hex: "9E9E9E"
  - id: yellow
    hex: "FFFF00"
  - id: green
    hex: "00E400"
  - id: orange
    hex: "FF7E00"
  - id: red
    hex: "FF0000"
  - id: purple
    hex: "8F3F97"
  - id: maroon
    hex: "B0003A"

# 2.0" 320x240 IPS LCD (ILI9342C). The M5CORE model sets CS = GPIO14, DC = GPIO27 and reset = GPIO33
display:
  - platform: mipi_spi
    id: lcd
    model: M5CORE
    # The IPS panel needs this. If yours shows a white background with odd colours, set it to false
    invert_colors: true
    data_rate: 40MHz
    update_interval: 5s
    pages:
      - id: overview_page
        lambda: |-
          // Particulate matter, air quality index, temperature, humidity and VPD
          char buf[40];
          // Shows "--" until a sensor has a reading
          auto val = [&amp;buf](float v, const char *fmt) -&gt; const char * {
            if (std::isnan(v)) return "--";
            snprintf(buf, sizeof(buf), fmt, v);
            return buf;
          };
          auto row = [&amp;](int y, const char *label, const char *value, Color colour) {
            it.print(10, y, id(font_row), id(white), TextAlign::TOP_LEFT, label);
            it.print(310, y, id(font_row), colour, TextAlign::TOP_RIGHT, value);
          };
          // Section title between two lines
          auto heading = [&amp;](int y, const char *title, Color colour) {
            it.horizontal_line(0, y, 320, id(blue));
            it.print(160, y + 18, id(font_row), colour, TextAlign::BASELINE_CENTER, title);
            it.horizontal_line(0, y + 24, 320, id(blue));
          };
          // Clock, screen number and WiFi signal along the bottom
          auto footer = [&amp;](const char *page) {
            it.horizontal_line(0, 216, 320, id(blue));
            auto now = id(ha_time).now();
            if (now.is_valid()) it.strftime(10, 233, id(font_small), id(white), TextAlign::BASELINE_LEFT, "%H:%M", now);
            it.print(160, 233, id(font_small), id(grey), TextAlign::BASELINE_CENTER, page);
            if (!id(kit_wifi).is_connected()) {
              it.print(310, 233, id(font_small), id(red), TextAlign::BASELINE_RIGHT, "No WiFi");
            } else if (!std::isnan(id(wifi_signal_pc).state)) {
              it.printf(310, 233, id(font_small), id(white), TextAlign::BASELINE_RIGHT, "WiFi %.0f%%", id(wifi_signal_pc).state);
            }
          };

          it.rectangle(0, 0, 320, 240, id(blue));
          heading(0, "Particulate matter", id(yellow));
          if (id(pm_power).state) {
            row(27, "PM1", val(id(pm_1_0).state, "%.0f µg/m³"), id(white));
            row(49, "PM2.5", val(id(pm_2_5).state, "%.0f µg/m³"), id(white));
            row(71, "PM10", val(id(pm_10_0).state, "%.0f µg/m³"), id(white));
            // US EPA categories and colours
            float aqi = id(aqi_index).state;
            if (std::isnan(aqi)) {
              row(93, "AQI", "--", id(white));
            } else {
              const char *level = "Hazardous";
              Color level_colour = id(maroon);
              if (aqi &lt;= 50) { level = "Good"; level_colour = id(green); }
              else if (aqi &lt;= 100) { level = "Moderate"; level_colour = id(yellow); }
              else if (aqi &lt;= 150) { level = "Unhealthy (sensitive)"; level_colour = id(orange); }
              else if (aqi &lt;= 200) { level = "Unhealthy"; level_colour = id(red); }
              else if (aqi &lt;= 300) { level = "Very unhealthy"; level_colour = id(purple); }
              snprintf(buf, sizeof(buf), "%.0f %s", aqi, level);
              row(93, "AQI", buf, level_colour);
            }
          } else {
            row(27, "PM1", "Asleep", id(grey));
            row(49, "PM2.5", "Asleep", id(grey));
            row(71, "PM10", "Asleep", id(grey));
            row(93, "AQI", "Asleep", id(grey));
          }
          heading(119, "Environment", id(green));
          row(146, "Temperature", val(id(temperature).state, "%.1f °C"), id(white));
          row(168, "Humidity", val(id(humidity).state, "%.1f %%"), id(white));
          row(190, "VPD", val(id(vpd).state, "%.2f kPa"), id(white));
          footer("1/3");

      - id: particles_page
        lambda: |-
          // Both PM calibrations and the particle counts
          char buf[24];
          const bool pm_on = id(pm_power).state;
          // Shows "--" until there's a reading, or while the sensor is asleep
          auto val = [&amp;buf, pm_on](float v) -&gt; const char * {
            if (!pm_on || std::isnan(v)) return "--";
            snprintf(buf, sizeof(buf), "%.0f", v);
            return buf;
          };
          // Section title between two lines
          auto heading = [&amp;](int y, const char *title, Color colour) {
            it.horizontal_line(0, y, 320, id(blue));
            it.print(160, y + 18, id(font_row), colour, TextAlign::BASELINE_CENTER, title);
            it.horizontal_line(0, y + 24, 320, id(blue));
          };
          // Clock, screen number and WiFi signal along the bottom
          auto footer = [&amp;](const char *page) {
            it.horizontal_line(0, 216, 320, id(blue));
            auto now = id(ha_time).now();
            if (now.is_valid()) it.strftime(10, 233, id(font_small), id(white), TextAlign::BASELINE_LEFT, "%H:%M", now);
            it.print(160, 233, id(font_small), id(grey), TextAlign::BASELINE_CENTER, page);
            if (!id(kit_wifi).is_connected()) {
              it.print(310, 233, id(font_small), id(red), TextAlign::BASELINE_RIGHT, "No WiFi");
            } else if (!std::isnan(id(wifi_signal_pc).state)) {
              it.printf(310, 233, id(font_small), id(white), TextAlign::BASELINE_RIGHT, "WiFi %.0f%%", id(wifi_signal_pc).state);
            }
          };
          // PM row with the atmospheric value, then the CF=1 value
          auto pm_row = [&amp;](int y, const char *label, float atmos, float cf1) {
            it.print(10, y, id(font_row), id(white), TextAlign::TOP_LEFT, label);
            it.print(230, y, id(font_row), id(white), TextAlign::TOP_RIGHT, val(atmos));
            it.print(310, y, id(font_row), id(white), TextAlign::TOP_RIGHT, val(cf1));
          };
          // Particle counts in two columns
          auto count = [&amp;](int x, int y, const char *label, float v) {
            it.print(x, y, id(font_row), id(white), TextAlign::TOP_LEFT, label);
            it.print(x + 140, y, id(font_row), id(white), TextAlign::TOP_RIGHT, val(v));
          };

          it.rectangle(0, 0, 320, 240, id(blue));
          heading(0, "Particulate matter µg/m³", id(yellow));
          it.print(230, 29, id(font_small), id(grey), TextAlign::TOP_RIGHT, "Atmos.");
          it.print(310, 29, id(font_small), id(grey), TextAlign::TOP_RIGHT, "CF=1");
          pm_row(49, "PM1", id(pm_1_0).state, id(pm_1_0_std).state);
          pm_row(71, "PM2.5", id(pm_2_5).state, id(pm_2_5_std).state);
          pm_row(93, "PM10", id(pm_10_0).state, id(pm_10_0_std).state);
          heading(119, "Particles per 0.1 L", id(green));
          it.vertical_line(160, 143, 73, id(blue));
          count(10, 146, "&gt; 0.3 µm", id(particles_0_3).state);
          count(10, 168, "&gt; 0.5 µm", id(particles_0_5).state);
          count(10, 190, "&gt; 1.0 µm", id(particles_1_0).state);
          count(170, 146, "&gt; 2.5 µm", id(particles_2_5).state);
          count(170, 168, "&gt; 5.0 µm", id(particles_5_0).state);
          count(170, 190, "&gt; 10 µm", id(particles_10).state);
          footer("2/3");

      - id: status_page
        lambda: |-
          // WiFi, Home Assistant and the PM sensor
          char buf[32];
          auto row = [&amp;](int y, const char *label, const char *value, Color colour) {
            it.print(10, y, id(font_row), id(white), TextAlign::TOP_LEFT, label);
            it.print(310, y, id(font_row), colour, TextAlign::TOP_RIGHT, value);
          };
          // Section title between two lines
          auto heading = [&amp;](int y, const char *title, Color colour) {
            it.horizontal_line(0, y, 320, id(blue));
            it.print(160, y + 18, id(font_row), colour, TextAlign::BASELINE_CENTER, title);
            it.horizontal_line(0, y + 24, 320, id(blue));
          };
          // Clock, screen number and WiFi signal along the bottom
          auto footer = [&amp;](const char *page) {
            it.horizontal_line(0, 216, 320, id(blue));
            auto now = id(ha_time).now();
            if (now.is_valid()) it.strftime(10, 233, id(font_small), id(white), TextAlign::BASELINE_LEFT, "%H:%M", now);
            it.print(160, 233, id(font_small), id(grey), TextAlign::BASELINE_CENTER, page);
            if (!id(kit_wifi).is_connected()) {
              it.print(310, 233, id(font_small), id(red), TextAlign::BASELINE_RIGHT, "No WiFi");
            } else if (!std::isnan(id(wifi_signal_pc).state)) {
              it.printf(310, 233, id(font_small), id(white), TextAlign::BASELINE_RIGHT, "WiFi %.0f%%", id(wifi_signal_pc).state);
            }
          };

          it.rectangle(0, 0, 320, 240, id(blue));
          heading(0, "Network", id(red));
          const bool wifi_ok = id(kit_wifi).is_connected();
          // Shorten long network names so they don't run into the label
          std::string ssid = id(kit_ssid).state;
          if (ssid.length() &gt; 20) ssid = ssid.substr(0, 18) + "..";
          row(27, "WiFi", wifi_ok ? ssid.c_str() : "Not connected", wifi_ok ? id(white) : id(red));
          row(49, "IP", wifi_ok ? id(kit_ip).state.c_str() : "--", id(white));
          if (wifi_ok &amp;&amp; !std::isnan(id(wifi_signal_db).state)) {
            snprintf(buf, sizeof(buf), "%.0f dBm (%.0f%%)", id(wifi_signal_db).state, id(wifi_signal_pc).state);
            row(71, "Signal", buf, id(white));
          } else {
            row(71, "Signal", "--", id(white));
          }
          const bool ha_ok = id(kit_api).is_connected();
          row(93, "Home Assistant", ha_ok ? "Connected" : "Not connected", ha_ok ? id(green) : id(red));
          heading(119, "Device", id(green));
          row(146, "PM sensor", id(pm_power).state ? "Running" : "Asleep", id(pm_power).state ? id(green) : id(grey));
          int up = std::isnan(id(uptime_sec).state) ? 0 : (int) id(uptime_sec).state;
          snprintf(buf, sizeof(buf), "%dd %02dh %02dm", up / 86400, (up % 86400) / 3600, (up % 3600) / 60);
          row(168, "Uptime", buf, id(white));
          row(190, "ESPHome", ESPHOME_VERSION, id(white));
          footer("3/3");
</pre>
