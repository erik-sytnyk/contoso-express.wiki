# Logging

## Package

Package: "winston". Alternatives: "log4js", "bunyan".

## Usage details

There is logger helper which initialize a few winston loggers for error/debug logging. Default log location is /data/logs, that path is excluded from git repo. There are a logTimeStart/logTimeEnd methods, which can be used for time measurement as an alternative for console.time / console.timeEnd. 