# Klipper Exporter Dashboard (Snapmaker U1)

Dashboard for Klipper / Moonraker 3D printers using the Prometheus Klipper Exporter.

Uses metrics from Prometheus Klipper Exporter <https://github.com/scross01/prometheus-klipper-exporter>. Shows print progress and layers, extruder and heated bed temperatures, heater power, chamber and stepper driver temperatures, filament sensors, filament usage, and host CPU, memory, disk and network usage.

This dashboard is based on [dashboard 18467](https://grafana.com/grafana/dashboards/18467) by sonicdd. It was customized for a Snapmaker U1, adding gauges for the chamber, stepper drivers (TMC) and filament sensors, plus current print and lifetime filament usage.

## Requirements

* Klipper with Moonraker reachable from the exporter (default port `7125`)
* prometheus-klipper-exporter, scraped by Prometheus or a compatible TSDB (VictoriaMetrics works)
* These exporter modules enabled: `process_stats`, `network_stats`, `system_info`, `job_queue`, `printer_objects`, `history`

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
    # Enable if you have Snapmaker U1 top cover installed
    # - snapmaker_purifier
```

### Top Cover / Purifier (optional)

The Snapmaker U1 top cover adds a `[purifier]` Klipper object. The Top Cover / Purifier panels use the exporter's [`snapmaker_purifier`](https://github.com/scross01/prometheus-klipper-exporter/blob/main/docs/metrics/snapmaker-purifier.md) module, available in prometheus-klipper-exporter v0.18.0 and later.

Without the module or the top cover, those panels show "No data" and the rest of the dashboard still works.

## Panels

* **Print:** progress gauge and print layers (current layer, layer height, Z position)
* **Temperatures:** extruder and heated bed temperature, target and power over time, plus gauges for the hotend, bed heater, chamber and stepper drivers
* **Filament:** filament sensor status, filament used by the current print, and lifetime total filament used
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

[Back to Dashboard List](../README.md)
