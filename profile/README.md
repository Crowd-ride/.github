# Crowd.ride 🚌📍

> **Crowdsourced real-time public transport tracking using collaborative GPS and BLE proximity detection**

Crowd.ride is a proof-of-concept application that provides accurate real-time location data for public transport vehicles through passive crowdsourcing. By leveraging collective GPS data and Bluetooth Low Energy (BLE) signals from passengers' smartphones, the system triangulates vehicle positions without requiring integration with transport operators.

---

## 🎯 The Problem

Public transport apps rely on official real-time data feeds, which are often incomplete, delayed, or unavailable. Crowd.ride addresses this by:

- **Passive data collection**: Users contribute simply by using the app during their commute
- **Privacy-first design**: Rotating device IDs and minimal data retention
- **Universal applicability**: Works independently of official APIs or vehicle hardware
- **Community-driven**: More users = more accurate predictions

---

## 🏗️ Architecture

The system consists of three decoupled components:

**Mobile App (Flutter/Dart)** - Route planning UI and passive data collection client (GPS + BLE)

**Core Backend (Django/Python + PostGIS)** - Data ingestion, clustering, triangulation, map matching, and GTFS Realtime generation

**Routing Service (OpenTripPlanner 2.x)** - Route calculation using static GTFS schedules and real-time data

---

## 🚀 Implementation Phases

### Phase 1: MVP - Basic Routing
Static schedule-based routing foundation
- GTFS import (DELFI dataset)
- Route planning with map display
- Station search

### Phase 2: Crowdsourcing Client
Passive data collection from devices
- Motion activity detection
- BLE beacon advertising (rotating anonymous IDs)
- BLE scanning for nearby devices
- Background data upload

### Phase 3: Backend Processing
Transform raw data into vehicle positions
- Data ingestion and clustering (group users by BLE matches)
- Weighted GPS averaging
- Map matching to GTFS shapes
- Trip matching to schedules
- GTFS Realtime feed generation

### Phase 4: Live Visualization
Real-time updates in the app
- Live vehicle positions on map
- Delay predictions in routing
- WebSocket-based updates

---

## 🛠️ Technology Stack

| Component | Technology |
|-----------|-----------|
| Mobile App | Flutter (Dart) |
| Backend | Django (Python), PostgreSQL, PostGIS |
| Routing Engine | OpenTripPlanner 2.x |
| Maps | OpenStreetMap via flutter_map |
| Real-time Communication | WebSockets |
| Data Format | GTFS, GTFS Realtime |

---

## 🔒 Privacy & Data Protection

Privacy is a core principle:

- **Rotating device IDs**: BLE identifiers change every 15 minutes
- **Minimal data**: Only location, timestamp, and proximity data
- **No personal information**: No accounts or persistent identifiers
- **Immediate aggregation**: Server-side data is anonymized instantly
- **GDPR compliant**: Designed for European data protection standards

> ⚠️ **This is a proof-of-concept project.** Production deployment requires comprehensive privacy impact assessment and legal review.

---

## 🎓 Project Context

Crowd.ride is a student research project exploring innovative solutions for public transport data gaps. The goal is to demonstrate technical feasibility and potentially transfer the technology to transport operators or the open-source community.

---

## 📄 License

Every project in this organization profile is licensed under GPL-3.0 license

---

## 📚 Resources

- [DELFI GTFS Dataset](https://www.opendata-oepnv.de/ht/de/organisation/delfi/startseite)
- [OpenTripPlanner Documentation](https://docs.opentripplanner.org/)
- [GTFS Realtime Reference](https://gtfs.org/realtime/)

---

## 👥 Team

Built with ❤️ by two students passionate about improving public transport and open data.

---

## ⚖️ Legal Notice

This project is not affiliated with any transport operator. All GTFS data is sourced from publicly available open data portals. Designed for research and educational purposes.

**For transport operators:** Interested in this technology? Let's talk about collaboration or technology transfer.

---

*Last updated: December 2025*
