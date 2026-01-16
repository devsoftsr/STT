# Hikvision HCNetSDK – Cursor Reference

This document is the main reference for Cursor.

SDK scope:
- Offline playback from NVR
- Audio extraction from playback
- Multi-camera support

Key SDK APIs:
- NET_DVR_Init
- NET_DVR_Login_V40
- NET_DVR_PlayBackByTime
- NET_DVR_SetPlayDataCallBack

Audio handling:
- Audio frames are delivered via fPlayDataCallBack
- dwDataType == NET_DVR_PACKET_TYPE_AUDIO
- pBuffer contains compressed audio stream
- PTS must be preserved

Related files:
- Playback demo: /CHCNetSDK.cs
- Help: /Device NetWork SDK Programming Manual.chm
