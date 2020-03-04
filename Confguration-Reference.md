# Complete configuration example

```
symfonycasts_reset_password:
  request_password_repository: App\Repository\PasswordResetRequestRepository
  lifetime: 3600
  throttle_limit: 3600
  enable_garbage_collection: true
```

## Parameters:

### `request_password_repository`

_Required_

The complete namespace of the repository for the ResetPasswordRequest entity. If you used `make:reset-password`, this will be `App\Repository\ResetPasswordRequestRepository`.

### `lifetime`

_Optional_ - Defaults to `3600` seconds

This is the length of time a reset password request is valid for in seconds after it has been created. 