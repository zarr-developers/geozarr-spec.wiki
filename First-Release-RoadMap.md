# First Release Roadmap

The SWG approved a V1 roadmap at the February 2026 meeting. The target is OAB review by **summer 2026**.

Progress is tracked on the [GitHub Project Board](https://github.com/orgs/zarr-developers/projects/12).

GeoZarr V1 is built on three modular, composable Zarr conventions:

| Convention | Repo |
|------------|------|
| **geo-proj** (`proj:`) | [zarr-conventions/geo-proj](https://github.com/zarr-conventions/geo-proj) |
| **spatial** (`spatial:`) | [zarr-conventions/spatial](https://github.com/zarr-conventions/spatial) |
| **multiscales** | [zarr-conventions/multiscales](https://github.com/zarr-conventions/multiscales) |

## Milestone 1: V1 Release Candidate

All content complete and ready for formal review. No new features after this point.

**Exit Criteria:**
- All three conventions finalized
- Conformance classes defined
- Normative language (RFC 2119) applied throughout
- JSON Schemas stable and validated
- At least 3 implementations documented (Candidate maturity)
- Code owner designated for each convention
- Test dataset suite available
- Documentation complete (quickstart, composition guide, compatibility matrix)

See the [project board](https://github.com/orgs/zarr-developers/projects/12) for current issue status.

## Milestone 2: V1 Architecture Board Review

**Target:** Summer 2026

Submit to OGC Architecture Board for technical review and public comment.

**Exit Criteria:**
- Spec document in OGC format
- Public comment period completed (30–60 days)
- Comments addressed

## Milestone 3: V1 SWG Vote

Final SWG vote for adoption as OGC Standard.

**Exit Criteria:**
- OAB review complete
- SWG vote passed
- Release artifacts published
- All conventions at Candidate maturity (3+ implementations)

## Post-V1

Deferred to future releases:
- Linked datasets convention (multi-variable relationships, heterogeneous coordinates)

## Convention Maturity Reference

Per the [Zarr Conventions Framework](https://github.com/zarr-conventions/.github/blob/main/profile/README.md):

| Maturity | Min Implementations | Stability |
|----------|-------------------|-----------|
| Proposal | 0 | Not stable — breaking changes expected |
| Pilot | 1 | Approaching stability |
| **Candidate** | **3** | **Mostly stable — breaking changes require new version** |
| Stable | 6 | Completely stable — review process required |
