# 🏋️‍♂️ GymSense Embeddable Widget

**GymSense** is an **AI-powered movement tracking engine** that can be embedded into your website or mobile app to validate physical activities such as **push-ups, squats, or planks**. It requires accessing user's camera to track the movement.

You can integrate GymSense as:

- 🧩 **Web Embed:** via `<iframe>`
- 📱 **Cross Platform (Web, iOS, Android):** via the [React Native SDK](https://www.npmjs.com/package/gymsense-rn)

## 🎯 App Goals

GymSense is built to empower **parent apps** to verify that users actually perform physical activities.

For example:

> “Hold a plank for 60 seconds”  
> “Do 10 jumping jacks”

GymSense:

1. Tracks user movement in real time using AI pose estimation.
2. Validates exercise performance (repetitions or duration).
3. Sends a structured **summary message** back to your app when the session completes.
4. Your app can then continue its own logic — e.g., update rewards, unlock levels, or record progress.

## 🚀 Quick Start

### 1. Get Your API Key

Each GymSense partner is assigned a **static API key**, used for all server-side API requests. Every successful session loaded will deduct your credits.

### 2. Generate a Temporary Token

You’ll need to obtain a **temporary access token** (valid for 1 hour) before initializing GymSense.

#### Request

```bash
curl --request GET \
  --url https://gymsense.xlabs.id/api/token \
  --header 'authorization: Bearer YOUR_STATIC_API_KEY'
```

#### Response

```json
{
  "token": "YOUR_GENERATED_TOKEN"
}
```

⚠️ Note: Always call this endpoint from your backend server — never from the client side.

### 3. Get Available Exercises

This endpoint returns all supported exercise types and their tracking modes.

#### Request

```bash
curl --request GET \
  --url https://gymsense.xlabs.id/api/exercises \
  --header 'authorization: Bearer YOUR_STATIC_API_KEY'

```

#### Response

```json
{
  "exercises": [
    { "id": "jumping_jacks", "type": "repetition" },
    { "id": "lunges", "type": "repetition" },
    { "id": "planks", "type": "duration" },
    { "id": "pushups", "type": "repetition" },
    { "id": "squats", "type": "repetition" }
  ]
}
```

### 4. Embed GymSense in Your App

Once you have the token, you can embed GymSense via an iframe or WebView.

#### Example HTML Embed

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Awesome Fitness App</title>
  </head>
  <body>
    <!-- Embed GymSense app -->
    <iframe
      id="gymsense"
      src="https://gymsense.xlabs.id?activity=jumping_jacks&target=10&auth_token=TEMPORARY_ACCESS_TOKEN"
      width="800"
      height="600"
      style="border: 1px solid #ccc"
      allow="camera"
    ></iframe>

    <script>
      // Listen for messages from GymSense
      window.addEventListener("message", (event) => {
        if (event.data.source == "gymsense") {
          console.log("[GymSense] Message: ", event.data.type);
          console.log(
            "[GymSense] Result: " + JSON.stringify(event.data.payload)
          );
        }
      });
    </script>
  </body>
</html>
```

## 🧭 Query Parameters

| Parameter    | Type   | Description                                                                      | Example      |
| ------------ | ------ | -------------------------------------------------------------------------------- | ------------ |
| `activity`   | string | Exercise ID from `/api/exercises`                                                | `planks`     |
| `target`     | number | Target reps or duration (seconds for duration-based, count for repetition-based) | `60`         |
| `auth_token` | string | One-hour valid token generated via `/api/token`                                  | `eyJhbGci..` |

## 📤 Message Protocol

When a GymSense session completes, it posts a message to the parent app.

Message format:

```json
{
  "source": "gymsense",
  "type": "SESSION_COMPLETE",
  "payload": {
    "start": 1739201000,
    "end": 1739201060,
    "duration": 60,
    "activity": "planks",
    "type": "duration",
    "count": 60,
    "accuracy": 98
  }
}
```

| Field      | Type   | Description                                         |
| ---------- | ------ | --------------------------------------------------- |
| `start`    | number | Session start timestamp (seconds)                   |
| `end`      | number | Session end timestamp (seconds)                     |
| `duration` | number | Session Duration in seconds                         |
| `activity` | string | Exercise identifier (e.g., `"planks"`, `"pushups"`) |
| `type`     | string | Exercise type `"repetition"` or `"duration"`        |
| `count`    | number | Number of reps or seconds completed                 |
| `accuracy` | number | Average accuracy percentage (0–100)                 |

## 📱 React Native Integration

To use GymSense in a react-native app, install the SDK:

```bash
npm install gymsense-rn
```

Usage:

```tsx
import { View, Platform, StyleSheet } from "react-native";
import { GymSense } from "gymsense-rn";
import type { GymSenseResult } from "gymsense-rn";

export default function Index() {
  return (
    <View style={styles.safeArea}>
      <GymSense
        token="your_token_here"
        activity="lunges"
        target={8}
        onResult={(result: GymSenseResult) => {
          console.log("GymSense Activity Completed");
          console.log("Activity:", result.activity);
          console.log("Start:", result.start);
          console.log("End:", result.end);
          console.log("Duration:", result.duration);
          console.log("Accuracy:", result.accuracy);
        }}
        debug={false}
      />
    </View>
  );
}

const styles = StyleSheet.create({
  safeArea: {
    flex: 1,
    backgroundColor: "transparent",
    paddingBottom: Platform.OS === "android" ? 50 : 0,
  },
});
```

## 🖼️ Screenshots

### Web

<img src="images/GymSense-Web.png" alt="Web Screenshot" width="500"/>

### Native

<div style="display: flex; gap: 10px; align-items: flex-start;">
  <img src="images/GymSense-Android.png" alt="Android Screenshot" height="500"/>
  <img src="images/GymSense-iOS.png" alt="iOS Screenshot" height="500"/>
</div>

## 🔐 Security Best Practices

- Always call `/api/token` from your backend server, not client-side code.
- The returned `auth_token` is safe to expose to clients (short-lived).
- Tokens expire after 1 hour.
- Do not expose your static API key publicly.

## 🔒 Privacy & Data Handling

GymSense respects user privacy and does not upload or store any video or image data.

- All camera processing (pose detection, counting, validation) is done locally on the user’s device.
- Only numerical summaries (e.g., count, duration, accuracy) are sent back to your parent app.
- No personal data or visuals leave the device.

## 🌐 Resources

🌍 Product Page: https://xlabs.id/gymsense  
📦 React Native SDK: https://www.npmjs.com/package/gymsense-rn  
💬 Support: support@xlabs.id
