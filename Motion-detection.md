# Motion Detection & Imaging

## Overview

When the motion sensor is **enabled** from the dashboard, the GPIO controller monitors GPIO 14 (PIR sensor). On a LOW→HIGH transition, it spawns `upload.py` as a background subprocess to capture and upload an image.

---

## PIR Sensor Behaviour

The HC-SR501 requires approximately **60 seconds** to calibrate on power-up. `motion.py` (the original standalone script) includes an explicit `time.sleep(60)` warmup before monitoring begins.

In the integrated `piGPIO_controller.py`, the warmup is skipped since the thread only activates when the user enables motion from the dashboard — by which point the sensor should already be stable.

A **10-second cooldown** between captures prevents a single motion event from triggering hundreds of uploads, this cooldown can be adjusted.

---

## Capture and Upload Pipeline (`upload.py`)

```python
# Step 1: Capture image
subprocess.run(["rpicam-still", "-o", "temp_image.jpg"])

# Step 2: Build timestamped filename
file_name = f"motion_captured_@_{timestamp}"

# Step 3: Upload to Cloudinary
upload_result = cloudinary.uploader.upload(
    "temp_image.jpg",
    public_id=file_name,
    folder="motion_captures"
)

# Step 4: Post URL to Node.js
requests.post("http://127.0.0.1:8000/motion-event", json={
    "image_link": upload_result['secure_url']
})
```

Node.js receives the URL and inserts it into the `event_history` table with `event_type = 'MOTION'`.

---

## Why Cloudinary (not Google Drive)

The project initially used Google Drive via OAuth2 (`test.py` generated `token.json`). The problem: Google Drive sharing links produce a redirect page, not a raw image URL. Using a Drive link as an `<img src>` renders nothing in the browser.

Cloudinary returns a direct `https://res.cloudinary.com/...` URL that browsers can embed directly. This made it the right choice for displaying captured images in the History tab.

---

## Viewing Captures

In the **History** page:
- The most recent image capture is shown as a full-width hero banner.
- All motion events appear in the event log table.
- Clicking a row opens a modal with the full image.

In the **Dashboard** page:
- The 4 most recent events are shown; MOTION events display the thumbnail if a URL is present.