![logo](https://github.com/jackrizza/provider/blob/main/iconset/secondary_with_header.png)

- Table of contents
    - [Summary Overview](https://github.com/jackrizza/provider/wiki/Summary-%E2%80%90-Overview)
    - [Interface](https://github.com/jackrizza/provider/wiki/Interface)
    - [Provider](https://github.com/jackrizza/provider/wiki/Provider)
    - [CLI Interface](https://github.com/jackrizza/provider/wiki/Cli-Client)



Provider is a cache-first data hub that sits between your apps and external APIs. It stores JSON results in SQLite, serves responses from the DB whenever possible, and stitches only the missing slices when a request spans uncached ranges—giving you low-latency reads with minimal upstream calls.