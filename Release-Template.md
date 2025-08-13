```
### Notable changes

#### Added
- New "MatchmakerProcessor" hook to set custom matching behaviour tapping into the complete ticket pool.

#### Changed
- Update Satori client to latest API spec.
- Process all Apple subscriptions in receipt latest_receipt_info and return the one with higher expiry time.
- 增强 etcd 连接, 支持 etcd cluster

#### Fixed
- Fix an issue where the leaderboard ranks were sometimes incorrectly calculated when fetching a previous page of records.

#### NOTE
For developers who use the Go server runtime support. The nakama-common package at v1.39.0 must be used with this release.  
`env GO111MODULE=on go get "github.com/doublemo/nakama-common/runtime@v1.39.0"`

For developers who use the JS server runtime support. The nakama-common package at v1.39.0 must be used with this release. 
`"nakama-runtime": "github:doublemo/nakama-common#v1.39.0",`

**Full Changelog**: https://github.com/playwindgames/nakama-plus/compare/v3.28.2...v3.29.0
```