## Table `users`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `int4` | Primary |
| `email` | `text` |  Unique |
| `password_hash` | `text` |  |
| `name` | `text` |  Nullable |
| `role_id` | `int4` |  Nullable |
| `created_by_user_id` | `int4` |  Nullable |
| `updated_by_user_id` | `int4` |  Nullable |
| `is_active` | `bool` |  |

## Table `server`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `int4` | Primary |
| `server_name` | `text` |  Unique |
| `database_name` | `text` |  |
| `url` | `text` |  Nullable |
| `username` | `text` |  Nullable |
| `password` | `text` |  Nullable |
| `created_by_user_id` | `int4` |  Nullable |
| `updated_by_user_id` | `int4` |  Nullable |

## Table `license`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `int4` | Primary |
| `enterprise_id` | `int4` |  |
| `server_id` | `int4` |  |
| `type_of_service` | `text` |  |
| `intelisis_menu` | `text` |  Nullable |
| `intelisis_version` | `text` |  Nullable |
| `modules` | `text` |  Nullable |
| `cfdi_version` | `text` |  Nullable |
| `csd_certificate` | `text` |  Nullable |
| `csd_expiration_date` | `date` |  Nullable |
| `change_ce` | `text` |  Nullable |
| `created_by_user_id` | `int4` |  Nullable |
| `updated_by_user_id` | `int4` |  Nullable |

## Table `service_order`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `int4` | Primary |
| `license_id` | `int4` |  |
| `order_number` | `text` |  Nullable Unique |
| `status` | `text` |  |
| `available_licenses` | `int4` |  |
| `average_monthly_licenses` | `numeric` |  |
| `unit_cost_iva` | `numeric` |  |
| `months` | `int4` |  |
| `order_date` | `timestamptz` |  Nullable |
| `license_start_date` | `date` |  Nullable |
| `total_cost_iva` | `numeric` |  |
| `request_data` | `text` |  Nullable |
| `order_data` | `text` |  Nullable |

## Table `enterprise`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `int4` | Primary |
| `code_enterprise` | `text` |  Unique |
| `name` | `text` |  Unique |
| `plaza` | `text` |  Nullable |
| `is_active` | `bool` |  |
| `created_by_user_id` | `int4` |  |
| `updated_by_user_id` | `int4` |  Nullable |
| `created_at` | `timestamptz` |  |
| `updated_at` | `timestamptz` |  Nullable |

## Table `enterprise_tenant`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `enterprise_id` | `int4` | Primary |
| `tenant_id` | `int4` | Primary |
| `created_at` | `timestamptz` |  |
| `created_by_user_id` | `int4` |  Nullable |

## Table `tenant`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `int4` | Primary |
| `name` | `text` |  Unique |
| `description` | `text` |  Nullable |
| `link` | `text` |  Nullable Unique |
| `is_active` | `bool` |  |
| `created_by_user_id` | `int4` |  |
| `updated_by_user_id` | `int4` |  Nullable |
| `created_at` | `timestamptz` |  |
| `updated_at` | `timestamptz` |  Nullable |

## Table `token_blacklist`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `uuid` | Primary |
| `token` | `text` |  Unique |
| `revoked_at` | `timestamptz` |  Nullable |
| `expires_at` | `timestamptz` |  Nullable |
| `created_at` | `timestamptz` |  Nullable |

## Table `biometric_device`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `int4` | Primary |
| `tenant_id` | `int4` |  |
| `brand` | `text` |  |
| `model` | `text` |  |
| `serial_number` | `text` |  Unique |
| `reception_date` | `date` |  Nullable |
| `installation_date` | `date` |  Nullable |
| `warranty_period` | `text` |  Nullable |
| `status` | `bool` |  Nullable |
| `location_state` | `text` |  Nullable |
| `branch` | `text` |  Nullable |
| `hc_count` | `int4` |  Nullable |
| `observations` | `text` |  Nullable |
| `created_by_user_id` | `int4` |  |
| `updated_by_user_id` | `int4` |  Nullable |
| `created_at` | `timestamptz` |  |
| `updated_at` | `timestamptz` |  Nullable |

## Table `roles`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `int4` | Primary |
| `name` | `varchar` |  Unique |
| `description` | `text` |  Nullable |
| `created_at` | `timestamptz` |  Nullable |
| `updated_at` | `timestamptz` |  Nullable |

## Table `permissions`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `int4` | Primary |
| `name` | `varchar` |  Unique |
| `description` | `text` |  Nullable |
| `resource` | `varchar` |  |
| `action` | `varchar` |  |
| `created_at` | `timestamptz` |  Nullable |

## Table `user_roles`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `int4` | Primary |
| `user_id` | `int4` |  |
| `role_id` | `int4` |  |
| `assigned_at` | `timestamptz` |  Nullable |
| `assigned_by` | `int4` |  Nullable |

## Table `role_permissions`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `int4` | Primary |
| `role_id` | `int4` |  |
| `permission_id` | `int4` |  |

## Table `enterprise_certificates`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `int4` | Primary |
| `enterprise_id` | `int4` |  |
| `type` | `text` |  |
| `cer_url` | `text` |  Nullable |
| `key_url` | `text` |  Nullable |
| `password` | `text` |  Nullable |
| `expiration_date` | `date` |  |
| `created_at` | `timestamptz` |  Nullable |
| `created_by_user_id` | `int4` |  Nullable |

## Table `enterprise_documents`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `int4` | Primary |
| `enterprise_id` | `int4` |  |
| `category` | `text` |  |
| `filename` | `text` |  |
| `file_url` | `text` |  |
| `expiration_date` | `date` |  Nullable |
| `created_at` | `timestamptz` |  Nullable |
| `created_by_user_id` | `int4` |  Nullable |

## Table `enterprise_settings`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `enterprise_id` | `int4` | Primary |
| `payment_period` | `text` |  Nullable |
| `salary_zone` | `text` |  Nullable |
| `isr_calculation_type` | `text` |  Nullable |
| `use_sdi` | `bool` |  Nullable |
| `custom_holidays` | `jsonb` |  Nullable |
| `user_limit` | `int4` |  Nullable |
| `updated_at` | `timestamptz` |  Nullable |

## Table `enterprise_contact`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `int4` | Primary |
| `enterprise_id` | `int4` |  |
| `role` | `text` |  |
| `name` | `text` |  Nullable |
| `email` | `text` |  |
| `phone` | `text` |  Nullable |

## Table `enterprise_branch`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `int4` | Primary |
| `enterprise_id` | `int4` |  |
| `name` | `text` |  |
| `address` | `text` |  Nullable |
| `phone` | `text` |  Nullable |
| `is_active` | `bool` |  Nullable |

## Table `enterprise_log`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `int4` | Primary |
| `enterprise_id` | `int4` |  Nullable |
| `user_id` | `int4` |  Nullable |
| `action` | `text` |  |
| `details` | `jsonb` |  Nullable |
| `created_at` | `timestamptz` |  Nullable |

## Table `enterprise_subscription`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `int4` | Primary |
| `enterprise_id` | `int4` |  |
| `plan_name` | `text` |  |
| `max_users` | `int4` |  Nullable |
| `max_timbres` | `int4` |  Nullable |
| `price` | `numeric` |  Nullable |
| `renewal_date` | `date` |  |
| `status` | `text` |  Nullable |

## Table `service_provider`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `int4` | Primary |
| `name` | `text` |  |
| `url_api` | `text` |  Nullable |
| `is_active` | `bool` |  Nullable |

## Table `client`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `int4` | Primary |
| `code_client` | `text` |  Unique |
| `business_name` | `text` |  |
| `commercial_name` | `text` |  Nullable |
| `rfc` | `text` |  Unique |
| `industry` | `text` |  Nullable |
| `contact_name` | `text` |  Nullable |
| `email` | `text` |  Nullable |
| `phone` | `text` |  Nullable |
| `created_by_user_id` | `int4` |  |
| `updated_by_user_id` | `int4` |  Nullable |
| `created_at` | `timestamptz` |  |
| `updated_at` | `timestamptz` |  Nullable |
| `is_active` | `bool` |  |

## Table `enterprise_risk_rate`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `int4` | Primary |
| `enterprise_id` | `int4` |  |
| `registration_number` | `text` |  |
| `presentation_folio` | `text` |  Nullable |
| `presentation_date` | `date` |  Nullable |
| `observations` | `text` |  Nullable |
| `risk_rate` | `numeric` |  |
| `class` | `text` |  |
| `fiscal_year` | `int4` |  |
| `start_date` | `date` |  |
| `end_date` | `date` |  Nullable |
| `created_by_user_id` | `int4` |  |
| `updated_by_user_id` | `int4` |  Nullable |
| `created_at` | `timestamptz` |  Nullable |
| `updated_at` | `timestamptz` |  Nullable |

## RLS Policies

### `roles`

| Policy | Command | Roles | Action | USING | WITH CHECK |
|--------|---------|-------|--------|-------|------------|
| `Allow insert for all roles (anon)` | INSERT | anon, authenticated | PERMISSIVE | — | `true` |
| `Delete roles` | DELETE | anon, authenticated | PERMISSIVE | `true` | — |
| `Enable read access for all roles` | SELECT | public | PERMISSIVE | `true` | — |
| `Upd for all roles` | UPDATE | public | PERMISSIVE | `true` | `true` |

### `users`

| Policy | Command | Roles | Action | USING | WITH CHECK |
|--------|---------|-------|--------|-------|------------|
| `Allow insert for all users (anon)` | INSERT | anon | PERMISSIVE | — | `true` |
| `Enable read access for all users` | SELECT | public | PERMISSIVE | `true` | — |

### `permissions`

| Policy | Command | Roles | Action | USING | WITH CHECK |
|--------|---------|-------|--------|-------|------------|
| `Allow insert for all permissions (anon)` | INSERT | anon, authenticated | PERMISSIVE | — | `true` |
| `Delete permissions` | DELETE | anon, authenticated | PERMISSIVE | `true` | — |
| `Enable read access for all permisions` | SELECT | public | PERMISSIVE | `true` | — |
| `Upd for all permissions` | UPDATE | public | PERMISSIVE | `true` | `true` |

### `user_roles`

| Policy | Command | Roles | Action | USING | WITH CHECK |
|--------|---------|-------|--------|-------|------------|
| `Allow insert for all users roles (anon)` | INSERT | anon, authenticated | PERMISSIVE | — | `true` |
| `Deelete user roles` | DELETE | anon, authenticated | PERMISSIVE | `true` | — |
| `Enable read access for all user roles` | SELECT | public | PERMISSIVE | `true` | — |
| `Upd for all user roles` | UPDATE | public | PERMISSIVE | `true` | `true` |

### `tenant`

| Policy | Command | Roles | Action | USING | WITH CHECK |
|--------|---------|-------|--------|-------|------------|
| `Allow insert for all users (anon)` | INSERT | anon, authenticated | PERMISSIVE | — | `true` |
| `Delete tenants` | DELETE | anon, authenticated | PERMISSIVE | `true` | — |
| `Read for all users` | SELECT | public | PERMISSIVE | `true` | — |
| `Upd for all users` | UPDATE | public | PERMISSIVE | `true` | `true` |

### `role_permissions`

| Policy | Command | Roles | Action | USING | WITH CHECK |
|--------|---------|-------|--------|-------|------------|
| `Allow insert for all roles permissions (anon)` | INSERT | anon, authenticated | PERMISSIVE | — | `true` |
| `Delete role and permissions` | DELETE | anon, authenticated | PERMISSIVE | `true` | — |
| `Enable read access for all role permissions` | SELECT | public | PERMISSIVE | `true` | — |
| `Upd role and permission` | UPDATE | public | PERMISSIVE | `true` | `true` |

### `enterprise`

| Policy | Command | Roles | Action | USING | WITH CHECK |
|--------|---------|-------|--------|-------|------------|
| `Enable read access for all users` | SELECT | public | PERMISSIVE | `true` | — |
| `Upd for all users` | UPDATE | public | PERMISSIVE | `true` | `true` |

### `enterprise_tenant`

| Policy | Command | Roles | Action | USING | WITH CHECK |
|--------|---------|-------|--------|-------|------------|
| `Enable read access for all users` | SELECT | public | PERMISSIVE | `true` | — |

### `biometric_device`

| Policy | Command | Roles | Action | USING | WITH CHECK |
|--------|---------|-------|--------|-------|------------|
| `Allow insert biometric_device for all users` | INSERT | anon, authenticated | PERMISSIVE | — | `true` |
| `Enable read access for all users` | SELECT | public | PERMISSIVE | `true` | — |

### `token_blacklist`

| Policy | Command | Roles | Action | USING | WITH CHECK |
|--------|---------|-------|--------|-------|------------|
| `Allow insert for all users (anon)` | INSERT | anon, authenticated | PERMISSIVE | — | `true` |

### `client`

| Policy | Command | Roles | Action | USING | WITH CHECK |
|--------|---------|-------|--------|-------|------------|
| `Allow insert for all users` | INSERT | anon, authenticated | PERMISSIVE | — | `true` |
| `Enable read access for all users` | SELECT | public | PERMISSIVE | `true` | — |

### `enterprise_risk_rate`

| Policy | Command | Roles | Action | USING | WITH CHECK |
|--------|---------|-------|--------|-------|------------|
| `Enable read access for all users` | SELECT | public | PERMISSIVE | `true` | — |

