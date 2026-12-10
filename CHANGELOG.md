# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## UNRELEASED (YYYY-MM-DD)

### Changed

- `ApiError` messages no longer include the error's source, to avoid text repetition in
  downstream error messages

### Version 0.4.0 (2026-12-08)

### Breaking changes

- `hightorrent` dependency has been bumped to `v0.5.0`, see breaking changes in that
  project's [CHANGELOG](https://github.com/angrynode/hightorrent/blob/v0.5.0/CHANGELOG.md)

## Version 0.3.0 (2026-06-02)

### Breaking changes

- `AddSource` no longer has public constructor associated methods, construct the
  enum variant directly
- `AddSource` `MagnetStr`, `MagnetFile` and `TorrentFile` variants have been deprecated
  in favor of `Magnet` and `Torrent` variants which expect a typed `hightorrent::MagnetLink`
  and `hightorrent::TorrentFile` respectively, in order to reduce the chances to fail
  parsing later in the backend ; this also enables to add an already-parsed torrent
  from memory and not from disk
- `AddBuilder::magnet` and `AddBuilder::torrent` also expect parsed arguments

### Changed

- `QBittorrentClient::add` has been replaced with `Api::add` which has a default implementation
  that will be used by other backends in the future; this does not break the existing API

## Version 0.2.2 (2026-05-28)

### Added

- `QBittorrentClient` methods `new_not_logged_in` and `do_login` enable building a client
  without actually performing a login
- `QBittorrentClient::qbittorrent_version` returns the qbittorrent daemon version
- `sea-orm` feature flag enables [sea-orm](https://docs.rs/sea-orm/) integration in
  hightorrent dependency

## Version 0.2.1 (2025-08-28)

This is a minor release only updating the docs, to specify the qBittorrent API versions supported.

## Version 0.2.0 (2025-08-27)

This is a small release focusing on listing torrent files from API, and supporting the latest QBittorrent releases.

### Added

- `QBittorrentClient` now implements `Debug`
- `QBittorrentClient::get_files` lists files in given torrent (only Bittorrent v1 supported at the moment)
- the hightorrent crate is now directly re-exported to avoid version mismatch

### Changed

- **Breaking change:** QBittorrent API v2.12 is now the minimum supported API version, despite being still
  undocumented upstream at the time of writing ([upstream pull request](https://github.com/qbittorrent/wiki/pull/29))

## Version 0.1.0 (2025-03-23)

### Added

- Initial release
