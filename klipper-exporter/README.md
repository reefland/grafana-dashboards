# Klipper Exporter Dashboard (Snapmaker U1)

Dashboard for the Snapmaker U1 4-toolhead Klipper / Moonraker 3D printer, using the Prometheus Klipper Exporter.

Uses metrics from Prometheus Klipper Exporter <https://github.com/scross01/prometheus-klipper-exporter>. Shows print progress and layers, the temperature of every toolhead, the active hotend, heated bed temperature and power, chamber and stepper driver temperatures, filament status per feeder channel with spool color, filament usage, the top cover / purifier, and host CPU, memory, disk and network usage.

This dashboard is based on [dashboard 18467](https://grafana.com/grafana/dashboards/18467) by sonicdd. It was customized for the Snapmaker U1, adding per-toolhead extruder temperatures, an active hotend gauge, feeder-based filament status, gauges for the chamber and stepper drivers (TMC), current print and lifetime filament usage, and top cover / purifier panels.

## Requirements

* Grafana 13.4 or later. The Filament Status tiles take their spool color from a "Config from query results" transform in dynamic field name mode, which earlier versions do not have.
* Klipper with Moonraker reachable from the exporter (default port `7125`)
* prometheus-klipper-exporter **v0.19.0 or later**, scraped by Prometheus or a compatible TSDB (VictoriaMetrics works)
* These exporter modules enabled: `process_stats`, `network_stats`, `system_info`, `job_queue`, `printer_objects`, `history`, `snapmaker_filament_feed`

When the exporter scrapes the printer through its `/probe` endpoint, pass each module as a separate `modules` parameter. Do not use one comma-separated value, for example:

```yaml
params:
  target:
    - 192.168.1.50:7125
  modules:
    - process_stats
    - network_stats
    - system_info
    - job_queue
    - printer_objects
    - history
    - snapmaker_filament_feed
    # Enable if you have Snapmaker U1 top cover installed
    # - snapmaker_purifier
```

### Multiple Toolheads

From v0.19.0 the `printer_objects` module reports every extruder as `klipper_extruders_*{extruder="extruder|extruder1|extruder2|extruder3"}`, plus `klipper_toolhead_active_extruder_info`. The dashboard shows these as toolheads `T0` to `T3`. The older unlabeled `klipper_extruder_*` metrics only report `T0`, so they show a parked toolhead while another one prints.

### Filament Status

The Filament Status tiles use the exporter's [`snapmaker_filament_feed`](https://github.com/scross01/prometheus-klipper-exporter/blob/main/docs/metrics/snapmaker-filament-feed.md) module. It reads filament presence from the U1 feeders, and material, sub type and spool color from the printer's filament settings. A loaded channel shows a tile such as `T3 PLA SnapSpeed · Loaded` in the spool's color. An empty channel shows `T2 · Empty` in gray.

The `klipper_filament_sensor_detected` metric is not used. On the U1 it comes from filament motion sensors, which report detected on empty channels. The material settings are kept after a spool is removed, so the tiles only show the material for channels the feeder reports as loaded.

### Top Cover / Purifier (optional)

The Snapmaker U1 top cover adds a `[purifier]` Klipper object. The Top Cover / Purifier panels use the exporter's [`snapmaker_purifier`](https://github.com/scross01/prometheus-klipper-exporter/blob/main/docs/metrics/snapmaker-purifier.md) module, available in prometheus-klipper-exporter v0.18.0 and later.

Without the module or the top cover, those panels show "No data" and the rest of the dashboard still works.

## Panels

* **Print:** progress gauge and print layers (current layer, layer height, Z position)
* **Extruders:** temperature of every toolhead, the target for toolheads that heated during the time range, and the part cooling fan. On the U1 the `fan` object follows the active toolhead's part fan. After a print, the target line drops to 0.
* **Temperatures:** heated bed temperature, target and power over time, plus gauges for the active hotend, bed heater, chamber and stepper drivers
* **Filament:** filament status per feeder channel, filament used by the current print, and lifetime total filament used
* **Host:** CPU temperature, CPU usage (system and Moonraker), network RX/TX, memory usage, and disk usage, free and total
* **Top Cover / Purifier:** top cover detected or not detected, filter life used and hours remaining, fan RPM (cavity fan and filter fan) and fan speed (cavity, filter and exhaust fans). The exhaust fan has no tachometer, so it shows speed only.

### Filter Life

The U1 counts filter use as the run time of the purifier's internal circulation (filter) fan, reported as `inner_fan_work_time`. External circulation vents heat without using the filter, so it does not count. The touchscreen shows a filter replacement guide after 720 hours. The timer counts run time only; it does not measure the filter itself.

## Variables

* **Data Source:** your Prometheus-compatible data source
* **job:** lists only jobs that export `klipper_system_cpu`. Defaults to `klipper-exporter`.
* **instance:** the printer, filtered by the selected job
* **Filter Life (hours):** internal circulation hours before filter replacement. Defaults to `720`, the Snapmaker U1 reminder interval.

![Dashboard Screen Shot](klipper_exporter_snapmaker_u1-1.png)
![Dashboard Screen Shot](klipper_exporter_snapmaker_u1-2.png)

Available on [Grafana](https://grafana.com/grafana/dashboards/26285-klipper-dashboard-snapmaker-u1/) as ID: `26285`

## Single-Tool Version

[`klipper-exporter.json`](klipper-exporter.json) is the earlier version of this dashboard. It only uses the unlabeled `klipper_extruder_*` metrics and the filament motion sensors, so it works with exporter versions before v0.19.0 and with Grafana 13.0. On the U1 it only shows toolhead `T0`. It is not published on grafana.com.

[Back to Dashboard List](../README.md)
