# Trace a synthetic civic report through local processing

## Prepare a privacy-safe fixture

Use a staged road photo with no people, license plates or embedded personal location data in a local environment.

Assign a synthetic location and a recognizable test description so the report cannot be confused with a real complaint.

## Check media storage identity

Submit one fixture to a local instance backed by MinIO. Record the returned report identifier.

Compare the linked storage object against the original file. Avoid publishing temporary signed links.

## Observe queue transitions

With a local worker available, record the report state before submission and after processing.

Match worker activity to the report identifier to separate queue delay from detection time.
