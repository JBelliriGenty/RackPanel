# Changelog

## 1.3.0 (2026-11-28)

- Apple Silicon hosts (a Mac Studio running `macmon serve`, scraped by the
  host's agent): the temperature and the fans come from `macmon_*` series
  when the host has no hwmon, in the Nodes screen, the alerts and the host
  detail. A host with hwmon is read as before.
- macOS fills its RAM with cache, so the agent's "used" reads about 100 %.
  A host that exposes `macmon_memory_ram_used_bytes` shows used/total from
  macmon (Activity Monitor's figure) instead, and so does its total RAM in
  the host detail.

## 1.2.2 (2026-11-25)

- Kiosk agent: the Wi-Fi interface is looked up at each read, not once at
  start. An agent that started before `wlp1s0` appeared showed no SSID and
  no signal. `WIFI_IF` still wins.
- Server: when Prometheus does not answer (the nightly backup freezes it
  for about 19 s), `/api/state` serves the last good data for 120 s
  (`STALE_SECONDS`), with `stale: true` and `stale_s` (its age). After that
  it returns the 502 error as before.
  The 120 s bound is tested at each call, so it holds to the second.
  `/api/topology` carries the same `stale` and `stale_s` flags.

## 1.2.1 (2026-11-19)

- Host temperature: read from CPU and disk drivers only (`coretemp`,
  `k10temp`, `zenpower`, `cpu_thermal`, `nvme`, `drivetemp`). Super I/O
  chips such as the NCT6798 expose unwired inputs reading 108-117 °C,
  which slipped under the 110 °C guard and raised false alerts.

## 1.2.0 (2026-11-17)

- Tiles: a host that exposes fans shows their speeds as one more value
  (`↻ 1450 · 1100`, in rpm), on the Nodes screen and wherever a host tile is
  drawn. `/api/state` gains `fans` per host (rpm by sensor name, or null).

## 1.1.1 (2026-11-17)

- Example: the fake Prometheus answers the fan query with two fans in rpm
  on the hosts that report a temperature (it answered with a temperature).

## 1.1.0 (2026-11-17)

- Host sheet: a "Fans" chart, one line per fan the host exposes through
  node_exporter (`node_hwmon_fan_rpm`, label `sensor`). Empty headers
  (0 rpm) are left out; a host without the metric shows no chart.

## 1.0.1 (2026-11-10)

- Host names are compared without case everywhere: a guest whose name
  Cairn Map spells differently from Prometheus (`web` and `WEB`) is still
  grouped under its node on the VM screen and coloured on the topology, and a
  node listed in `config.json` in another case still gets its big card and
  stays off the VM screen.

## 1.0.0 (2026-11-10)

First public release. Rack Panel first ran one home lab's rack screen;
this release turns everything that was specific to it into a setting.

- `config.json` (`-c`): Prometheus, nodes and other bare metal, and the
  sources as modules switched on one by one: `hostmetrics`, `uptime_kuma`,
  `mikrotik`, `docker`, `backups`, `topology`, `restart`. A module left out
  runs no query and its screens hide. Unknown keys are reported at start
  with the closest known one.
- English and French: English by default, `lang` in the config, and a
  language switch in Settings (kept by the screen, or by the browser).
- `--json` prints the state once; `/api/config` tells the page about the
  install (title, modules, WAN port, VLAN cards), never an address.
- Kiosk: the agent is `rack-panel-kiosk`, installed with `kiosk/install.sh`
  on Debian (cage + Chromium, foreground VT, compositor scaling, no
  translate bubble, no sleep).
- `example/`: a made-up lab served by a fake Prometheus, to try it without
  monitoring.
- Docker image `ghcr.io/jbellirigenty/rack-panel` (amd64, arm64).
