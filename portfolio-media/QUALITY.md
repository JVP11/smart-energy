# Smart Energy — quality and validation

The existing Flask/PostgreSQL academic project includes schemas, deployment notes and route tests.

## Reproduce
Use the root README and deployment instructions with a disposable test database. Keep credentials outside source control. Record dependency versions and test output.

## Quality checklist
- Exercise authenticated and unauthenticated routes with separate test users.
- Verify authorization for records owned by another user.
- Check invalid numeric inputs and database constraints.
- Validate tariff calculations against dated reference examples.
- Measure query timings on a synthetic dataset with known size.

No security certification, current tariff accuracy or scalability benchmark is asserted. Keep real customer data out of public demonstrations.
