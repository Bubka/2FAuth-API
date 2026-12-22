# Change log

## [1.11.0] - 2026-12-22

### Added

- `/api/v1/twofaccounts/{id}/otp-logs` GET path
- `/api/v1/towfaccounts/{id}/favorite` PATCH path
- `/api/v1/users/{id}/sso-conversion` POST path
- `/api/v1/users/{id}/sso-id` PATCH path
- `/api/v1/users/{id}/email` PATCH path
- `/api/v1/users/{id}/email/verification-link` POST path
- `email_verification_satisfied` and `pending_email` properties in `Users` resource description.

## [1.10.0] - 2026-06-08

### Added

- `is_borrowed`, `shared_by`, `is_shared` and `is_shared_with_all` properties in `2FAccount` resource description.  
  See GET `/api/v1/twofaccounts/{id}` and GET `/api/v1/twofaccounts`
- `/api/v1/twofaccounts/{id}/owner` PATCH path
- `/api/v1/twofaccounts/{id}/recipients` GET path
- `/api/v1/twofaccounts/{id}/shares` GET, POST, DELETE paths
- `/api/v1/twofaccounts/{id}/shares/all` POST path
- `/api/v1/twofaccounts/{id}/shares/{userid}` DELETE path
- Documentation for `/api/v1/features` GET path

## [1.9.0] - 2026-01-10

### Added

- `/api/v1/icons/packs` GET path
- `/api/v1/groups/reorder` POST path

### Fixed

- Missing `orderedIds` property in `/api/v1/twofaccounts/reorder` POST response

## [1.8.0] - 2025-06-18

### Added

- `/api/v1/icons/default` POST path

## [1.7.0] - 2025-03-27

### Added

- `403` response for the PUT operation of path `/api/v1/user/preferences/{name}`
- `409` response for the POST operation of path `/api/v1/groups/{id}/assign`
- `locked` property in the `userPreference` model

## [1.6.0] - 2024-11-08

### Added

- New `otpauth` query parameter for the GET operation of path `/api/v1/twofaccounts/export` to force data export as otpauth URIs instead of the 2FAuth json format.

## [1.5.0] - 2024-09-27

### Added

- New `group_id` property for POST and PUT operations of the `/api/v1/twofaccounts` path

## [1.4.0] - 2024-05-14

### Added

- `/api/v1/users/{id}/authentications` GET path

## [1.3.0] - 2024-03-15

### Added

- `/api/v1/users` paths
- `oauth_provider` property to the response body of `/api/v1/user` GET path

## [1.2.0] - 2023-12-22

### Added

- `/api/v1/user` GET path
- `ids` and `withOtp` query parameters to the `/api/v1/twofaccounts` GET path

## [1.1.0] - 2023-03-23

### Added

- `/api/v1/user/preferences` GET path
- `/api/v1/user/preferences/{name}` GET & PUT paths
- `/api/v1/twofaccounts/export` GET path
- `/api/v1/twofaccounts/migration` POST path
- Error 500 to file upload endpoints responses

### Changed

- Identify Settings endpoints as Admin only endpoints with tags
- Request body for Icon & QRcode POST are now binary format
- Update QR code paths descriptions

### Deprecated

- `/user/name` GET path

### Removed

- 404 response from `/api/v1/twofaccounts/otp` POST path

## [1.0.0] - 2022-04-13

Initial release
