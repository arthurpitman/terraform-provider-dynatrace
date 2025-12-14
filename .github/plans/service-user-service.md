# Implementation Plan: IAM Service User service

## Executive Summary
Implement service to manage service users in Dynatrace IAM. Service users are non-human identities used for API access and automation. This implementation will follow the same patterns as IAM users and IAM groups.

## API Overview
Based on the Dynatrace API spec (https://api.dynatrace.com/spec/#/Service%20user%20management):

**Endpoints**:
- `POST /iam/v1/accounts/{accountUuid}/service-users` - Create service user
- `GET /iam/v1/accounts/{accountUuid}/service-users/{serviceUserId}` - Get service user
- `PUT /iam/v1/accounts/{accountUuid}/service-users/{serviceUserId}` - Update service user
- `DELETE /iam/v1/accounts/{accountUuid}/service-users/{serviceUserId}` - Delete service user
- `GET /iam/v1/accounts/{accountUuid}/service-users` - List service users. Results are returned in pages.

**Service User Properties**:
- `uid` (UUID) - Service user identifier (read-only)
- `email` (string) - Service user email (read-only)
- `name` (string) - Service user name (required)
- `description` (string) - Service user description (optional)
- `groups` (array of UUIDs) - Group memberships (optional)

## Current State
**Does Not Exist**: No implementation currently exists for IAM service users service in the codebase.

## Implementation of Service Client
**File**: `dynatrace/api/iam/serviceusers/service.go` (new)

Implement service client following the pattern from `dynatrace/api/iam/users/service.go`:

```go
type ServiceUserServiceClient struct {
    clientID     string
    accountID    string
    clientSecret string
    tokenURL     string
    endpointURL  string
}

// CRUD operations:
func (me *ServiceUserServiceClient) Create(ctx context.Context, serviceUser *settings.ServiceUser) (*api.Stub, error)
func (me *ServiceUserServiceClient) Get(ctx context.Context, uid string, v *settings.ServiceUser) error
func (me *ServiceUserServiceClient) Update(ctx context.Context, uid string, serviceUser *settings.ServiceUser) error
func (me *ServiceUserServiceClient) Delete(ctx context.Context, uid string) error
func (me *ServiceUserServiceClient) List(ctx context.Context) (api.Stubs, error)
func (me *ServiceUserServiceClient) SchemaID() string // "accounts:iam:serviceusers"
```

**Key Implementation Details**:

- Base URL: `{endpointURL}/iam/v1/accounts/{accountUuid}/service-users`
- Use IAM OAuth client `iam.NewIAMClient(me)`
- Strip `urn:dtaccount:` prefix from account ID
- Handle separate group assignment `PUT [/service-users/{uid}/groups`
- Return UUID as resource ID
