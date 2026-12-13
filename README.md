# WeDelivery: robot and drone parcel delivery

A team-built web application for choosing a delivery option, placing an order,
and following a ground robot or drone through delivery. The repository contains
the Spring Boot API, React frontend, API contract, and system-design notes.

## See it in action

- [Demo video](https://drive.google.com/file/d/1LmvHoaOCVHW9oY1x9GtkUEpRVLjyN9SY/view) (Google Drive; access depends on the video's sharing settings)
- [System architecture and database design](docs/system_architecture_and_database_design.md)
- [API contract](api-contract.md)

![System architecture](docs/images/system_architecture.png)

## What the application covers

- Multi-step ordering from address entry through delivery-option selection and payment.
- Robot routes on the road network and direct-flight drone routes, displayed on a map.
- Delivery-area and vehicle constraints in the dispatch flow.
- Order history, live tracking, and delivery confirmation.

## Stack and repository layout

| Area | Implementation |
| --- | --- |
| Backend | Java, Spring Boot, PostgreSQL (`server/`) |
| Frontend | React, Zustand, Leaflet (`web/`) |
| Mapping | OSRM routing and map visualization |
| Design and checks | `docs/`, `postman/`, `api-contract.md` |

## Contribution context

This is a team project. My work included the multi-step ordering workflow,
API integration, and backend support for route visualization and delivery-area
validation. The shared API contract enabled frontend and mapping work to proceed
in parallel. Other components were implemented collaboratively.

For local setup, use the instructions in `server/` and `web/`; external routing,
mapping, and model services may require configuration before all features work.
