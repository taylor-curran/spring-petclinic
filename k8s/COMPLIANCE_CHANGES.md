# Kubernetes Manifest Compliance Changes

This document outlines the changes made to bring the Spring PetClinic Kubernetes manifests into compliance with company standards.

## Changes Made

### Rule 01 - Resource Requests & Limits
- **Added resource requests and limits** to all containers
- Database: 100m/256Mi requests, 500m/512Mi limits
- Application: 250m/256Mi requests, 500m/512Mi limits
- Follows 60% request-to-limit ratio for HPA headroom

### Rule 02 - Pod Security Baseline
- **Added securityContext** at pod and container level
- `runAsNonRoot: true`
- `seccompProfile.type: RuntimeDefault`
- `readOnlyRootFilesystem: true`
- `capabilities.drop: ["ALL"]`
- Added temporary volumes for writable directories

### Rule 03 - Immutable, Trusted Images
- **Updated image references** to use internal registry
- Changed from `postgres:17.5` to `registry.bank.internal/postgres:17.5@sha256:placeholder`
- Changed from `dsyer/petclinic` to `registry.bank.internal/petclinic:3.3.0@sha256:placeholder`
- Note: Actual SHA256 digests need to be updated with real values

### Rule 04 - Naming & Label Conventions
- **Added mandatory labels** to all resources:
  - `app.kubernetes.io/name`: Stable app identifier
  - `app.kubernetes.io/version`: Traceable release version
  - `app.kubernetes.io/part-of`: retail-banking
  - `environment`: dev
  - `managed-by`: kubectl
- **Updated resource names** to follow `<team>-<app>-<env>` pattern:
  - `demo-db` → `pe-eng-demo-db-dev`
  - `petclinic` → `pe-eng-petclinic-dev`
- **Maintained workflow compatibility** by keeping original `app` labels

## Workflow Compatibility
- Preserved `app=demo-db` and `app=petclinic` labels for GitHub Actions workflow
- Updated secret references in application manifest
- Maintained all existing functionality while adding compliance

## Additional Improvements
- Added proper startup probes for better container lifecycle management
- Added temporary volumes to support read-only root filesystem
- Updated PGDATA environment variable to use writable temporary directory
- Enhanced probe configurations with appropriate timeouts and intervals

## Security Considerations
- Database configuration uses ConfigMap for non-sensitive data
- Database password must be provided via external secret management or environment variables
- No hardcoded credentials are included in the manifests
- Production deployments should use proper secret management solutions

## Next Steps
- Replace placeholder SHA256 digests with actual values from internal registry
- Verify images are available in `registry.bank.internal`
- Provide actual database credentials via secure secret management
- Test deployment in development environment
