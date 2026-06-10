# Решение домашнего задания 14 «Средство визуализации Grafana»


---

## Оглавление
- [Решение домашнего задания 14 «Средство визуализации Grafana»](#решение-домашнего-задания-14-средство-визуализации-grafana)
  - [Оглавление](#оглавление)
  - [Структура проекта](#структура-проекта)
    - [Задание 1. Запуск связки Prometheus + Grafana](#задание-1-запуск-связки-prometheus--grafana)
    - [Задание 2. Dashboard с панелями мониторинга](#задание-2-dashboard-с-панелями-мониторинга)
      - [Описание панелей и PromQL-запросы](#описание-панелей-и-promql-запросы)
        - [Панель 1 — Утилизация CPU (%)](#панель-1--утилизация-cpu-)
        - [Панель 2 — CPU Load Average (LA 1/5/15)](#панель-2--cpu-load-average-la-1515)
        - [Панель 3 — Свободная оперативная память](#панель-3--свободная-оперативная-память)
        - [Панель 4 — Свободное место на файловой системе](#панель-4--свободное-место-на-файловой-системе)
        - [Итоговая Dashboard](#итоговая-dashboard)
    - [Задание 3. Настройка Alert Rules](#задание-3-настройка-alert-rules)
      - [Alert для CPU Utilization](#alert-для-cpu-utilization)
      - [Alert для Load Average](#alert-для-load-average)
      - [Alert для RAM](#alert-для-ram)
      - [Alert для Filesystem](#alert-для-filesystem)
      - [Настройка канала уведомлений (Telegram)](#настройка-канала-уведомлений-telegram)
    - [Задание 4. JSON-модель Dashboard](#задание-4-json-модель-dashboard)
    - [Полезные команды](#полезные-команды)


---

## Структура проекта

```
grafana-hw/
├── docker-compose.yml
├── prometheus/
│   ├── prometheus.yml
│   └── rules/
│       └── alert.rules.yml
└── alertmanager/
    └── alertmanager.yml
```
---

### Задание 1. Запуск связки Prometheus + Grafana
**Скриншот:**
![alt text](images/1.png)

### Задание 2. Dashboard с панелями мониторинга

#### Описание панелей и PromQL-запросы

---

##### Панель 1 — Утилизация CPU (%)

**Название:** CPU Utilization (%)

**Описание:** Показывает процент использования процессора, вычисляемый как `100 - idle`.

```promql
100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
```

**Пояснение:**
- `node_cpu_seconds_total{mode="idle"}` — счётчик времени CPU в режиме простоя
- `rate(...[5m])` — скорость изменения за 5 минут
- `avg by(instance)` — усреднение по всем ядрам для каждого хоста
- `100 - (... * 100)` — перевод в проценты занятости

---

##### Панель 2 — CPU Load Average (LA 1/5/15)

**Название:** CPU Load Average

**Описание:** Средняя нагрузка на систему за 1, 5 и 15 минут.

```promql
# Load Average 1 минута
node_load1

# Load Average 5 минут
node_load5

# Load Average 15 минут
node_load15
```

---

##### Панель 3 — Свободная оперативная память

**Название:** Free RAM

**Описание:** Количество свободной памяти в байтах с переводом в читаемый формат.

```promql
node_memory_MemAvailable_bytes
```

---

##### Панель 4 — Свободное место на файловой системе

**Название:** Filesystem Free Space

**Описание:** Свободное дисковое пространство по точкам монтирования.

```promql
node_filesystem_avail_bytes{fstype!~"tmpfs|overlay|squashfs"}
```

Процент свободного места:

```promql
(node_filesystem_avail_bytes{fstype!~"tmpfs|overlay|squashfs"} 
  / node_filesystem_size_bytes{fstype!~"tmpfs|overlay|squashfs"}) * 100
```

---

##### Итоговая Dashboard
**Скриншот:**
![alt text](images/dashboard.png)

---

### Задание 3. Настройка Alert Rules

[Allert rules](Allert.yaml)

#### Alert для CPU Utilization

**Название:** High CPU Usage

```promql
# Условие срабатывания: CPU > 85% в течение 5 минут
100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100) > 85
```

**Настройки:**
| Параметр | Значение |
|----------|----------|
| Condition | IS ABOVE `85` |
| Evaluate every | `1m` |
| For | `5m` |
| Summary | `Высокая нагрузка на CPU {{ $values.A }}% on {{ $labels.instance }}` |

---

#### Alert для Load Average

**Название:** High Load Average

```promql
node_load1 > 2
```

**Настройки:**
| Параметр | Значение |
|----------|----------|
| Condition | IS ABOVE `2` |
| Evaluate every | `1m` |
| For | `5m` |
| Summary | `Высокий Load Average: {{ $values.A }} on {{ $labels.instance }}` |

---

#### Alert для RAM

**Название:** Low Free Memory

```promql
(node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100 < 10
```

**Настройки:**
| Параметр | Значение |
|----------|----------|
| Condition | IS BELOW `10` (процентов) |
| Evaluate every | `1m` |
| For | `5m` |
| Summary | `Мало свободной памяти {{ $labels.instance }}` |

---

#### Alert для Filesystem

**Название:** Low Disk Space

```promql
(node_filesystem_avail_bytes{fstype!~"tmpfs|overlay|squashfs"} 
  / node_filesystem_size_bytes{fstype!~"tmpfs|overlay|squashfs"}) * 100 < 15
```

**Настройки:**
| Параметр | Значение |
|----------|----------|
| Condition | IS BELOW `15` (процентов) |
| Evaluate every | `5m` |
| For | `10m` |
| Summary | `Мало места на диске {{ $labels.mountpoint }} ({{ $labels.instance }})` |

---

#### Настройка канала уведомлений (Telegram)

По причине блокировок Telegram данное задание выполнить не получается.

---

### Задание 4. JSON-модель Dashboard

[Dashboard.json](dashboard.json)

```json
{
  "apiVersion": "dashboard.grafana.app/v2",
  "kind": "Dashboard",
  "metadata": {
    "name": "adbvw7d",
    "namespace": "default",
    "uid": "c4b0379b-b62f-41c2-ba31-b5d80f264685",
    "resourceVersion": "1781085451115016",
    "generation": 33,
    "creationTimestamp": "2026-06-08T15:59:47Z",
    "labels": {
      "grafana.app/deprecatedInternalID": "1365906894471168"
    },
    "annotations": {
      "grafana.app/createdBy": "user:cfoj0jgm6y8zkf",
      "grafana.app/folder": "bfop7hor6am0wc",
      "grafana.app/saved-from-ui": "Grafana v13.0.2 (3fcdbc5a)",
      "grafana.app/updatedBy": "user:cfoj0jgm6y8zkf",
      "grafana.app/updatedTimestamp": "2026-06-10T09:57:31Z",
      "grafana.app/folderTitle": "Allert",
      "grafana.app/folderUrl": "/dashboards/f/bfop7hor6am0wc/allert"
    }
  },
  "spec": {
    "annotations": [
      {
        "kind": "AnnotationQuery",
        "spec": {
          "query": {
            "kind": "DataQuery",
            "group": "grafana",
            "version": "v0",
            "datasource": {
              "name": "-- Grafana --"
            },
            "spec": {}
          },
          "enable": true,
          "hide": true,
          "iconColor": "rgba(0, 211, 255, 1)",
          "name": "Annotations & Alerts",
          "builtIn": true
        }
      }
    ],
    "cursorSync": "Off",
    "editable": true,
    "elements": {
      "panel-1": {
        "kind": "Panel",
        "spec": {
          "id": 1,
          "title": "CPU Utilization (%)",
          "description": "Показывает процент использования процессора, вычисляемый как 100 - idle.",
          "links": [],
          "data": {
            "kind": "QueryGroup",
            "spec": {
              "queries": [
                {
                  "kind": "PanelQuery",
                  "spec": {
                    "query": {
                      "kind": "DataQuery",
                      "group": "prometheus",
                      "version": "v0",
                      "datasource": {
                        "name": "bfoj1gaoumnswa"
                      },
                      "spec": {
                        "editorMode": "code",
                        "exemplar": true,
                        "expr": "100 - (\r\navg by(instance)(\r\nrate(node_cpu_seconds_total{mode=\"idle\"}[5m])\r\n) * 100\r\n)",
                        "instant": false,
                        "legendFormat": "__auto",
                        "range": true
                      }
                    },
                    "refId": "A",
                    "hidden": false
                  }
                }
              ],
              "transformations": [],
              "queryOptions": {}
            }
          },
          "vizConfig": {
            "kind": "VizConfig",
            "group": "gauge",
            "version": "13.0.2",
            "spec": {
              "options": {
                "barShape": "flat",
                "barWidthFactor": 0.3,
                "effects": {
                  "barGlow": false,
                  "centerGlow": false,
                  "gradient": true
                },
                "endpointMarker": "point",
                "minVizHeight": 75,
                "minVizWidth": 75,
                "orientation": "auto",
                "reduceOptions": {
                  "calcs": [
                    "lastNotNull"
                  ],
                  "fields": "",
                  "values": false
                },
                "segmentCount": 1,
                "segmentSpacing": 0.3,
                "shape": "gauge",
                "showThresholdLabels": false,
                "showThresholdMarkers": false,
                "sizing": "auto",
                "sparkline": true,
                "textMode": "auto"
              },
              "fieldConfig": {
                "defaults": {
                  "unit": "percentunit",
                  "min": 0,
                  "thresholds": {
                    "mode": "percentage",
                    "steps": [
                      {
                        "value": 0,
                        "color": "green"
                      },
                      {
                        "value": 80,
                        "color": "red"
                      }
                    ]
                  },
                  "color": {
                    "mode": "palette-classic"
                  },
                  "fieldMinMax": false
                },
                "overrides": []
              }
            }
          },
          "transparent": true
        }
      },
      "panel-2": {
        "kind": "Panel",
        "spec": {
          "id": 2,
          "title": "CPU Load Average",
          "description": "Средняя нагрузка на систему за 1, 5 и 15 минут.",
          "links": [],
          "data": {
            "kind": "QueryGroup",
            "spec": {
              "queries": [
                {
                  "kind": "PanelQuery",
                  "spec": {
                    "query": {
                      "kind": "DataQuery",
                      "group": "prometheus",
                      "version": "v0",
                      "datasource": {
                        "name": "bfoj1gaoumnswa"
                      },
                      "spec": {
                        "editorMode": "code",
                        "expr": "node_load1",
                        "legendFormat": "{{LA1}}",
                        "range": true
                      }
                    },
                    "refId": "A",
                    "hidden": false
                  }
                },
                {
                  "kind": "PanelQuery",
                  "spec": {
                    "query": {
                      "kind": "DataQuery",
                      "group": "prometheus",
                      "version": "v0",
                      "datasource": {
                        "name": "bfoj1gaoumnswa"
                      },
                      "spec": {
                        "editorMode": "code",
                        "expr": "node_load5",
                        "instant": false,
                        "legendFormat": "{{LA5}}",
                        "range": true
                      }
                    },
                    "refId": "B",
                    "hidden": false
                  }
                },
                {
                  "kind": "PanelQuery",
                  "spec": {
                    "query": {
                      "kind": "DataQuery",
                      "group": "prometheus",
                      "version": "v0",
                      "datasource": {
                        "name": "bfoj1gaoumnswa"
                      },
                      "spec": {
                        "editorMode": "code",
                        "expr": "node_load15",
                        "instant": false,
                        "legendFormat": "{{LA15}}",
                        "range": true
                      }
                    },
                    "refId": "C",
                    "hidden": false
                  }
                }
              ],
              "transformations": [],
              "queryOptions": {}
            }
          },
          "vizConfig": {
            "kind": "VizConfig",
            "group": "timeseries",
            "version": "13.0.2",
            "spec": {
              "options": {
                "annotations": {
                  "clustering": -1,
                  "multiLane": false
                },
                "legend": {
                  "calcs": [],
                  "displayMode": "table",
                  "placement": "bottom",
                  "showLegend": true
                },
                "tooltip": {
                  "hideZeros": false,
                  "mode": "single",
                  "sort": "none"
                }
              },
              "fieldConfig": {
                "defaults": {
                  "unit": "short",
                  "thresholds": {
                    "mode": "absolute",
                    "steps": [
                      {
                        "value": 0,
                        "color": "green"
                      },
                      {
                        "value": 80,
                        "color": "red"
                      }
                    ]
                  },
                  "color": {
                    "mode": "palette-classic"
                  },
                  "custom": {
                    "axisBorderShow": true,
                    "axisCenteredZero": false,
                    "axisColorMode": "text",
                    "axisLabel": "",
                    "axisPlacement": "auto",
                    "barAlignment": 0,
                    "barWidthFactor": 0.6,
                    "drawStyle": "line",
                    "fillOpacity": 0,
                    "gradientMode": "none",
                    "hideFrom": {
                      "legend": false,
                      "tooltip": false,
                      "viz": false
                    },
                    "insertNulls": false,
                    "lineInterpolation": "smooth",
                    "lineStyle": {
                      "fill": "solid"
                    },
                    "lineWidth": 1,
                    "pointSize": 5,
                    "scaleDistribution": {
                      "type": "linear"
                    },
                    "showPoints": "auto",
                    "showValues": false,
                    "spanNulls": false,
                    "stacking": {
                      "group": "A",
                      "mode": "none"
                    },
                    "thresholdsStyle": {
                      "mode": "off"
                    }
                  }
                },
                "overrides": []
              }
            }
          },
          "transparent": true
        }
      },
      "panel-3": {
        "kind": "Panel",
        "spec": {
          "id": 3,
          "title": "Free RAM",
          "description": "Количество свободной памяти в байтах с переводом в читаемый формат.",
          "links": [],
          "data": {
            "kind": "QueryGroup",
            "spec": {
              "queries": [
                {
                  "kind": "PanelQuery",
                  "spec": {
                    "query": {
                      "kind": "DataQuery",
                      "group": "prometheus",
                      "version": "v0",
                      "datasource": {
                        "name": "bfoj1gaoumnswa"
                      },
                      "spec": {
                        "editorMode": "code",
                        "exemplar": false,
                        "expr": "(node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100",
                        "instant": false,
                        "interval": "",
                        "legendFormat": "{{label_name}}",
                        "range": true
                      }
                    },
                    "refId": "A",
                    "hidden": false
                  }
                }
              ],
              "transformations": [],
              "queryOptions": {}
            }
          },
          "vizConfig": {
            "kind": "VizConfig",
            "group": "stat",
            "version": "13.0.2",
            "spec": {
              "options": {
                "colorMode": "value",
                "graphMode": "area",
                "justifyMode": "auto",
                "orientation": "auto",
                "percentChangeColorMode": "standard",
                "reduceOptions": {
                  "calcs": [
                    "lastNotNull"
                  ],
                  "fields": "",
                  "values": false
                },
                "showPercentChange": false,
                "textMode": "auto",
                "wideLayout": true
              },
              "fieldConfig": {
                "defaults": {
                  "unit": "percent",
                  "min": 0,
                  "thresholds": {
                    "mode": "absolute",
                    "steps": [
                      {
                        "value": 0,
                        "color": "green"
                      },
                      {
                        "value": 80,
                        "color": "red"
                      }
                    ]
                  },
                  "color": {
                    "mode": "palette-classic"
                  }
                },
                "overrides": []
              }
            }
          },
          "transparent": true
        }
      },
      "panel-4": {
        "kind": "Panel",
        "spec": {
          "id": 4,
          "title": "Filesystem Free Space",
          "description": "Свободное дисковое пространство по точкам монтирования.",
          "links": [],
          "data": {
            "kind": "QueryGroup",
            "spec": {
              "queries": [
                {
                  "kind": "PanelQuery",
                  "spec": {
                    "query": {
                      "kind": "DataQuery",
                      "group": "prometheus",
                      "version": "v0",
                      "datasource": {
                        "name": "bfoj1gaoumnswa"
                      },
                      "spec": {
                        "editorMode": "code",
                        "expr": "node_filesystem_avail_bytes{fstype!~\"tmpfs|overlay|squashfs\"}",
                        "legendFormat": "__auto",
                        "range": true
                      }
                    },
                    "refId": "A",
                    "hidden": false
                  }
                }
              ],
              "transformations": [],
              "queryOptions": {}
            }
          },
          "vizConfig": {
            "kind": "VizConfig",
            "group": "bargauge",
            "version": "13.0.2",
            "spec": {
              "options": {
                "displayMode": "lcd",
                "legend": {
                  "calcs": [],
                  "displayMode": "table",
                  "placement": "bottom",
                  "showLegend": true
                },
                "maxVizHeight": 300,
                "minVizHeight": 16,
                "minVizWidth": 0,
                "namePlacement": "auto",
                "orientation": "vertical",
                "reduceOptions": {
                  "calcs": [
                    "lastNotNull"
                  ],
                  "fields": "",
                  "values": false
                },
                "showUnfilled": true,
                "sizing": "auto",
                "valueMode": "color"
              },
              "fieldConfig": {
                "defaults": {
                  "unit": "bytes",
                  "thresholds": {
                    "mode": "percentage",
                    "steps": [
                      {
                        "value": 0,
                        "color": "green"
                      },
                      {
                        "value": 10,
                        "color": "red"
                      },
                      {
                        "value": 20,
                        "color": "#EAB839"
                      }
                    ]
                  },
                  "color": {
                    "mode": "palette-classic"
                  }
                },
                "overrides": [
                  {
                    "__systemRef": "hideSeriesFrom",
                    "matcher": {
                      "id": "byNames",
                      "options": {
                        "mode": "exclude",
                        "names": [
                          "{device=\"/dev/nvme2n1p1\", fstype=\"ext4\", mountpoint=\"/var\"}"
                        ],
                        "prefix": "All except:",
                        "readOnly": true
                      }
                    },
                    "properties": []
                  }
                ]
              }
            }
          },
          "transparent": true
        }
      },
      "panel-5": {
        "kind": "Panel",
        "spec": {
          "id": 5,
          "title": "Allert Status",
          "description": "",
          "links": [],
          "data": {
            "kind": "QueryGroup",
            "spec": {
              "queries": [],
              "transformations": [],
              "queryOptions": {}
            }
          },
          "vizConfig": {
            "kind": "VizConfig",
            "group": "alertlist",
            "version": "13.0.2",
            "spec": {
              "options": {
                "alertInstanceLabelFilter": "",
                "alertName": "",
                "dashboardAlerts": false,
                "datasource": "-- Grafana --",
                "groupBy": [],
                "groupMode": "default",
                "maxItems": 20,
                "showInactiveAlerts": false,
                "sortOrder": 1,
                "stateFilter": {
                  "error": true,
                  "firing": true,
                  "noData": true,
                  "normal": true,
                  "pending": true,
                  "recovering": true
                },
                "viewMode": "list"
              },
              "fieldConfig": {
                "defaults": {},
                "overrides": []
              }
            }
          }
        }
      }
    },
    "layout": {
      "kind": "RowsLayout",
      "spec": {
        "rows": [
          {
            "kind": "RowsLayoutRow",
            "spec": {
              "title": "Info",
              "collapse": false,
              "hideHeader": true,
              "fillScreen": true,
              "layout": {
                "kind": "GridLayout",
                "spec": {
                  "items": [
                    {
                      "kind": "GridLayoutItem",
                      "spec": {
                        "x": 0,
                        "y": 0,
                        "width": 8,
                        "height": 10,
                        "element": {
                          "kind": "ElementReference",
                          "name": "panel-1"
                        }
                      }
                    },
                    {
                      "kind": "GridLayoutItem",
                      "spec": {
                        "x": 8,
                        "y": 0,
                        "width": 8,
                        "height": 10,
                        "element": {
                          "kind": "ElementReference",
                          "name": "panel-2"
                        }
                      }
                    },
                    {
                      "kind": "GridLayoutItem",
                      "spec": {
                        "x": 16,
                        "y": 0,
                        "width": 8,
                        "height": 10,
                        "element": {
                          "kind": "ElementReference",
                          "name": "panel-3"
                        }
                      }
                    },
                    {
                      "kind": "GridLayoutItem",
                      "spec": {
                        "x": 0,
                        "y": 10,
                        "width": 13,
                        "height": 12,
                        "element": {
                          "kind": "ElementReference",
                          "name": "panel-5"
                        }
                      }
                    },
                    {
                      "kind": "GridLayoutItem",
                      "spec": {
                        "x": 13,
                        "y": 10,
                        "width": 11,
                        "height": 12,
                        "element": {
                          "kind": "ElementReference",
                          "name": "panel-4"
                        }
                      }
                    }
                  ]
                }
              }
            }
          }
        ]
      }
    },
    "links": [],
    "liveNow": false,
    "preload": false,
    "tags": [],
    "timeSettings": {
      "timezone": "browser",
      "from": "now-30m",
      "to": "now",
      "autoRefresh": "auto",
      "autoRefreshIntervals": [
        "5s",
        "10s",
        "30s",
        "1m",
        "5m",
        "15m",
        "30m",
        "1h",
        "2h",
        "1d"
      ],
      "hideTimepicker": false,
      "fiscalYearStartMonth": 0
    },
    "title": "Dashboard",
    "variables": [],
    "preferences": {
      "layout": {
        "kind": "AutoGridLayout",
        "spec": {
          "maxColumnCount": 3,
          "columnWidthMode": "standard",
          "rowHeightMode": "standard",
          "items": []
        }
      }
    }
  }
}
```

### Полезные команды

```bash
# Просмотр логов
docker-compose logs -f grafana
docker-compose logs -f prometheus
docker-compose logs -f alertmanager

# Перезапуск после изменения конфигов
docker-compose restart prometheus
docker-compose restart alertmanager

# Горячая перезагрузка конфига Prometheus (без остановки)
curl -X POST http://localhost:9090/-/reload

# Горячая перезагрузка конфига Alertmanager
curl -X POST http://localhost:9093/-/reload

# Проверка синтаксиса rules-файла
docker run --rm -v $(pwd)/prometheus:/etc/prometheus \
  prom/prometheus promtool check rules /etc/prometheus/rules/alert.rules.yml

# Проверка синтаксиса alertmanager.yml
docker run --rm -v $(pwd)/alertmanager:/etc/alertmanager \
  prom/alertmanager amtool check-config /etc/alertmanager/alertmanager.yml

# Остановка и удаление
docker-compose down

# Остановка с удалением volumes
docker-compose down -v
```