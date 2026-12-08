# Table 6: Format Win Counts and 3-Zone Decisions Across 100 Datasets

| Network | Bandwidth_Mbps | Latency_ms | JSON_Wins | GZIP_JSON_Wins | MessagePack_Wins | MessagePack_GZIP_Wins | Orjson_Wins | Zstd_JSON_Wins | Dataset_Ties_0_2pct | Holm_Wilcoxon_Tied_Set | Aggregate_CI_Tied_Formats | GZIP_Zone_NoSwitch | GZIP_Zone_Evaluate | GZIP_Zone_Switch | MP_Zone_NoSwitch | MP_Zone_Evaluate | MP_Zone_Switch |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| FAST | 1000.0 | 1.0 | 0 | 0 | 1 | 0 | 99 | 0 | 1 | json_orjson | json_orjson | 100 | 0 | 0 | 100 | 0 | 0 |
| MODERATE | 100.0 | 15.0 | 0 | 0 | 3 | 1 | 83 | 13 | 74 | json_orjson | json_orjson | 100 | 0 | 0 | 100 | 0 | 0 |
| SLOW | 10.0 | 50.0 | 0 | 15 | 0 | 2 | 0 | 83 | 50 | json_zstd | json_zstd | 100 | 0 | 0 | 100 | 0 | 0 |
| VERY_SLOW | 1.0 | 150.0 | 0 | 59 | 0 | 0 | 0 | 41 | 95 | json_gzip | json_gzip/json_zstd | 100 | 0 | 0 | 100 | 0 | 0 |
