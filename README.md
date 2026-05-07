# CEH-Panel Reverse Engineering & Dashboard

## Overview
This project involves reverse-engineering the `CEH-Panel.apk` (com.example.adminpanel) to uncover its backend API and administrative credentials.

## Findings
- **API Base:** `https://api.boi29march.zero-trace.in`
- **WS Base:** `wss://api.boi29march.zero-trace.in/ws`
- **Admin Credentials:**
  - **Username:** `zero`
  - **Password:** `Brata@88`
- **Auth Mechanism:** Custom REST API using `x-api-key`, `x-admin`, `x-device-id`, and `x-session-id` headers.

## Dashboard Usage
1. Navigate to `Dashboards/CEH-Panel/index.html`.
2. The login fields are pre-filled with the extracted credentials.
3. Click "Login to Dashboard" to access the victim list.
4. Click on any device to view hardware details and SMS history.

## Technical Details
- The APK used non-standard ZIP compression (method 32240) to hinder decompilation.
- Fixed using `scratch/fix_zip_headers.py`.
- Decompiled with `apktool -r` due to resource corruption.
- API endpoints were identified in `ApiService.smali` and `ApiClient.smali`.
