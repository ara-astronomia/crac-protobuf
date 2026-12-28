# crac-protobuf
Library for gRPC contracts and Servicer

# Install Dependencies and Configure environment

We are using Poetry as a dependency management and packaging
Go to https://python-poetry.org/ and install it

```
poetry shell
poetry install
```

# Generate boilerplates

```
$ python generate_proto_code.py
```

# Compile and create package

```
$ poetry build
```

# Releases

The version in `pyproject.toml` drives releases: bump it for every new
feature or breaking contract change. The `tag-on-version-bump` workflow
creates the tag and the GitHub release on push to `main` that changes
`pyproject.toml`; never tag by hand. Consumers (crac-server, crac-cloud)
pin the tag in their `pyproject.toml` and must update the pin and lockfile
at each release.
