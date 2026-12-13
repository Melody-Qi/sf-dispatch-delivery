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

This is a team project. I served as a frontend lead: I set up the application
foundation and shared API contract, coordinated interface details with the
backend team, and helped integrate the ordering and tracking flows. I also
worked on route-map and tracking integration. The ordering wizard and other
screens had separate owners; they were not all implemented by me.

For local setup, use the instructions in `server/` and `web/`; external routing,
mapping, and model services may require configuration before all features work.
