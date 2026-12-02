# Silo Raspi Clean — QR Vision + ESP32 UART + MQTT Bridge

Bridge bersih khusus Raspberry Pi 3 untuk sistem **Silo Monitoring & Smart Conveyor**:
- Baca `TELEM`, `SCAN_REQ`, `SCAN_CANCEL` dari ESP32 via UART2 (`/dev/serial0`, 115200 bps).
- Deteksi objek ROI konveyor + scan QR (`pyzbar` + OpenCV fallback) dengan kalibrasi fokus kamera `v4l2-ctl`.
- Publish telemetri & hasil scan QR (+ snapshot JPEG) ke broker MQTT VPS (`silo/scm/telemetry/data`, `silo/scm/scan`), serta terima perintah kontrol (`silo/scm/telemetry/control`).
- Menyediakan live stream MJPEG (`/video_feed`) dan status JSON (`/api/status`) di port `5000`.

## Isi Repo

- `raspi_qr_bridge.py` — program utama bridge kamera + UART + MQTT + HTTP `:5000`
- `conveyor_bg.npz` — model background kalibrasi belt kosong
- `silo-bridge.service` — unit `systemd` auto-start Raspberry Pi (termasuk preset fokus kamera `v4l2-ctl`)
- `requirements.txt` — dependensi Python

## Instalasi di Raspberry Pi 3

```bash
sudo apt update
sudo apt install -y python3-opencv python3-numpy python3-serial python3-pyzbar libzbar0 python3-paho-mqtt v4l-utils
```

## Menjalankan Manual

```bash
python3 -u raspi_qr_bridge.py \
  --cam 0 --width 640 --height 360 --fps 30 \
  --port /dev/serial0 --focus 75 --boost 0 \
  --mqtt-host 43.173.26.42 --mqtt-port 1883 \
  --mqtt-user silo --mqtt-pass <PASSWORD_MQTT>
```

## Auto-Start (`systemd`)

1. Edit `silo-bridge.service` dan isi `--mqtt-pass` sesuai kredensial broker MQTT VPS.
2. Pasang dan aktifkan service:
   ```bash
   sudo cp silo-bridge.service /etc/systemd/system/silo-bridge.service
   sudo systemctl daemon-reload
   sudo systemctl enable --now silo-bridge.service
   ```
