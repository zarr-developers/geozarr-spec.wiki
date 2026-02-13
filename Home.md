# Welcome to the geozarr-spec wiki!

GeoZarr defines conventions for storing and accessing multidimensional georeferenced grids in [Zarr](https://zarr.dev/) format. Rather than a monolithic specification, GeoZarr is a set of **composable, modular Zarr conventions** that can be used independently or together.

## Core Conventions

| Convention | Namespace | Purpose | Repo |
|------------|-----------|---------|------|
| **geo-proj** | `proj:` | CRS information via EPSG codes, WKT2, or PROJJSON | [zarr-conventions/geo-proj](https://github.com/zarr-conventions/geo-proj) |
| **spatial** | `spatial:` | Affine transforms between array indices and coordinates | [zarr-conventions/spatial](https://github.com/zarr-conventions/spatial) |
| **multiscales** | `multiscales` | Pyramid structures and resolution levels | [zarr-conventions/multiscales](https://github.com/zarr-conventions/multiscales) |

All conventions are registered via the [`zarr_conventions`](https://github.com/zarr-conventions/.github/blob/main/profile/README.md) metadata array and identified by UUID.


## V1 Roadmap

The SWG approved a 3-milestone plan at the February 2026 meeting targeting OAB review by summer 2026:

1. **V1 Release Candidate** — Conventions reach "Candidate" maturity (3+ implementations)
2. **V1 Architecture Board Review** — Formal OGC AB presentation and public comment period
3. **V1 SWG Vote** — Final vote for adoption as OGC Standard

Progress is tracked on the [GitHub Project Board](https://github.com/orgs/zarr-developers/projects/12).

## Implementations

| Implementation | Language | geo-proj | spatial | multiscales |
|----------------|----------|----------|---------|-------------|
| eopf data-model | Python | Full | Full | Full |
| zarr-cm | Python | Full | Full | Full |
| geozarr-examples | Python | In-progress | In-progress | In-progress |
| rioxarray | Python | In progress | In progress | — |
| GDAL | C++ | Planned | Planned | Planned |
| OpenLayers | JavaScript | Read | Read | Read |
| TiTiler | Python | Read | Read | Read |

## Meetings

:calendar: **First Wednesday of each month**

:watch: **UTC**: 3:00PM | **EDT**: 11:00AM | **PDT**: 8:00AM | **CEST**: 5:00PM | [[more](https://www.worldtimebuddy.com/?qm=1&lid=100,12,5128581,5368361&h=100&date=2024-4-17&sln=15-16&hf=1)]

:link: [Join the meeting now](https://meet.google.com/jth-rstn-fwb) (or [by phone](https://tel.meet/jth-rstn-fwb?pin=9845739928663))

📝 [Minutes](https://hackmd.io/@briannapagan/geozarr-spec-swg)

## Get Involved

- **Google Group:** [geozarr](https://groups.google.com/u/2/g/geozarr) — updates and participation
- **GitHub:** [zarr-developers/geozarr-spec](https://github.com/zarr-developers/geozarr-spec) — issues, PRs, and discussion
- **Contributing:** See [CONTRIBUTING.md](https://github.com/zarr-developers/geozarr-spec/blob/main/CONTRIBUTING.md)

## Useful Resources

- GeoZarr Examples: https://developmentseed.org/geozarr-examples/
- [Demo videos playlist](https://youtube.com/playlist?list=PLzPGC4s5HQOPdeLoK1MXK6gEa1x2Az8Dn) (visualization, time series, performance comparisons)

## Presentations

- [E-AI Programme Working Group](https://zenodo.org/records/17898762) (Dec 2025)
- [OGC NetCDF SWG Annual Meeting](https://zenodo.org/records/17476613) (Oct 2025)
- [Zarr Summit](https://zenodo.org/records/17437725) (Oct 2025)

## Historical Context

The following writings from the earlier phase of the project introduce the fundamental concepts and motivation that led to the current conventions-based approach:

- [Structure Of GeoSpatial Data Systems](https://medium.com/@christophe.noel/structure-of-geospatial-data-ystems-4033d672c222?source=your_stories_page)
- [Geospatial Data Storage Model](https://medium.com/@christophe.noel/geospatial-data-storage-model-d7c3fb895031?source=your_stories_page)
- [Geospatial Data Model Encoding](https://medium.com/@christophe.noel/geospatial-data-model-encoding-1699f4cd5fb9?source=your_stories_page)
- [Geospatial Ecosystems — Scientific vs GIS Communities](https://medium.com/@christophe.noel/geospatial-ecosystems-scientific-vs-gis-communities-324b340bee1a?source=your_stories_page)
- [Motivation for a GeoZarr Unified EO Data Model](https://medium.com/@christophe.noel/motivation-for-a-geozarr-unified-eo-data-model-926dd2bec07a?source=your_stories_page)
