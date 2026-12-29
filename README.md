# libdatachannel, prebuilt for macOS and Linux

[libdatachannel](https://github.com/paullouisageneau/libdatachannel) publishes prebuilt libraries for Windows only. This fork builds the same, unchanged source for macOS (Apple silicon and Intel in one file) and Linux (x64), with OpenSSL inside. The files are in [releases](../../releases). For Windows, use the [official ones](https://github.com/paullouisageneau/libdatachannel/releases).

This branch only has the build. The source is taken from the original repository, so the fork doesn't need syncing.

## A new version

Actions, "Prebuilt", "Run workflow", with the version to build (and a newer OpenSSL, if there is one). It builds and tests, and makes a release. Or:

    gh workflow run prebuilt.yml -R RudyTheDev/libdatachannel -f version=0.25.0 -f openssl=3.5.10

libdatachannel is under the Mozilla Public License 2.0. Each zip has its licence and those of what's inside it.
