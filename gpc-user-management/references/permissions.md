# Google Play Permission Constants

Reference for permission values used with `gpc users invite` and `gpc users update`.

## Developer-level permissions (`--role`)

These apply across all apps in the developer account. Values are Google's `DeveloperLevelPermission` enum; GPC sends them as given, so a wrong name gets Google's 400. There is no `ADMIN` value.

| Permission | Description |
|-----------|-------------|
| `CAN_SEE_ALL_APPS` | Deprecated by Google: use `CAN_VIEW_NON_FINANCIAL_DATA_GLOBAL` |
| `CAN_VIEW_NON_FINANCIAL_DATA_GLOBAL` | View app info, listings, stats |
| `CAN_VIEW_FINANCIAL_DATA_GLOBAL` | View financial data and reports |
| `CAN_VIEW_APP_QUALITY_GLOBAL` | View vitals and app quality |
| `CAN_MANAGE_ORDERS_GLOBAL` | Manage orders and subscriptions |
| `CAN_REPLY_TO_REVIEWS_GLOBAL` | Reply to reviews |
| `CAN_MANAGE_PUBLIC_LISTING_GLOBAL` | Edit store listings |
| `CAN_MANAGE_PUBLIC_APKS_GLOBAL` | Release to production |
| `CAN_MANAGE_TRACK_APKS_GLOBAL` | Release to testing tracks |
| `CAN_MANAGE_TRACK_USERS_GLOBAL` | Manage testers |
| `CAN_MANAGE_DRAFT_APPS_GLOBAL` | Create and edit draft apps |
| `CAN_MANAGE_APP_CONTENT_GLOBAL` | Manage policy declarations (App content) |
| `CAN_MANAGE_DEEPLINKS_GLOBAL` | Manage deep links |
| `CAN_VIEW_CONNECTED_APPS_GLOBAL` | View connected apps in Play Console |
| `CAN_EDIT_CONNECTED_APPS_GLOBAL` | Edit connected apps in Play Console |
| `CAN_MANAGE_PERMISSIONS_GLOBAL` | Manage users and permissions (admin) |
| `CAN_EDIT_GAMES_GLOBAL`, `CAN_PUBLISH_GAMES_GLOBAL` | Play Games Services |
| `CAN_CREATE_MANAGED_PLAY_APPS_GLOBAL`, `CAN_CHANGE_MANAGED_PLAY_SETTING_GLOBAL` (deprecated) | Managed Google Play |

## Per-app permissions (`--grant`, and `--permissions` on `gpc grants create|update`)

Scoped to one app. Format for `--grant`: `com.example.app:PERM1,PERM2`. Values are Google's `AppLevelPermission` enum: the names above without `_GLOBAL`, plus `CAN_ACCESS_APP`, and without the account-only ones (see all apps, games, Managed Play, connected apps):

`CAN_VIEW_NON_FINANCIAL_DATA`, `CAN_VIEW_FINANCIAL_DATA`, `CAN_VIEW_APP_QUALITY`, `CAN_MANAGE_ORDERS`, `CAN_REPLY_TO_REVIEWS`, `CAN_MANAGE_PUBLIC_LISTING`, `CAN_MANAGE_PUBLIC_APKS`, `CAN_MANAGE_TRACK_APKS`, `CAN_MANAGE_TRACK_USERS`, `CAN_MANAGE_DRAFT_APPS`, `CAN_MANAGE_APP_CONTENT`, `CAN_MANAGE_DEEPLINKS`, `CAN_MANAGE_PERMISSIONS`, and `CAN_ACCESS_APP` (deprecated by Google: grant a narrower permission, or `CAN_VIEW_NON_FINANCIAL_DATA` for read-only access).

### Examples

```bash
# Developer-level: can view all apps' info
gpc users invite user@example.com \
  --role CAN_VIEW_NON_FINANCIAL_DATA_GLOBAL \
  --developer-id 1234567890

# Per-app: can manage releases only for com.example.app
gpc users invite user@example.com \
  --grant "com.example.app:CAN_MANAGE_PUBLIC_APKS,CAN_MANAGE_TRACK_USERS" \
  --developer-id 1234567890

# Mixed: view all apps, manage releases for one app
gpc users invite user@example.com \
  --role CAN_VIEW_NON_FINANCIAL_DATA_GLOBAL \
  --grant "com.example.app:CAN_MANAGE_PUBLIC_APKS" \
  --developer-id 1234567890
```

### Multiple app grants

```bash
# Grant different permissions for different apps
gpc users invite user@example.com \
  --grant "com.example.app1:CAN_MANAGE_PUBLIC_APKS" \
  --grant "com.example.app2:CAN_VIEW_NON_FINANCIAL_DATA,CAN_MANAGE_TRACK_USERS" \
  --developer-id 1234567890
```

## Common role patterns

### Read-only reviewer

```bash
gpc users invite reviewer@example.com \
  --role CAN_VIEW_NON_FINANCIAL_DATA_GLOBAL \
  --developer-id 1234567890
```

### Finance team

```bash
gpc users invite finance@example.com \
  --role CAN_VIEW_NON_FINANCIAL_DATA_GLOBAL CAN_VIEW_FINANCIAL_DATA_GLOBAL CAN_MANAGE_ORDERS_GLOBAL \
  --developer-id 1234567890
```

### QA / Release engineer

```bash
gpc users invite qa@example.com \
  --role CAN_VIEW_NON_FINANCIAL_DATA_GLOBAL CAN_MANAGE_TRACK_USERS_GLOBAL \
  --grant "com.example.app:CAN_MANAGE_PUBLIC_APKS" \
  --developer-id 1234567890
```

### Full app manager (single app)

```bash
gpc users invite manager@example.com \
  --grant "com.example.app:CAN_VIEW_NON_FINANCIAL_DATA,CAN_VIEW_FINANCIAL_DATA,CAN_MANAGE_ORDERS,CAN_MANAGE_PUBLIC_LISTING,CAN_MANAGE_PUBLIC_APKS,CAN_MANAGE_TRACK_USERS" \
  --developer-id 1234567890
```

## Propagation delay

Permission changes may take up to **48 hours** to propagate across Google's systems. During this time:

- The user's access may be inconsistent
- API calls made by the user's credentials may intermittently fail
- `gpc users get` will show the new permissions immediately, but enforcement is delayed

## Service account requirements

To manage users, your service account needs **Admin** access in the Google Play Console. This is a developer account-level setting, not a per-app grant.
