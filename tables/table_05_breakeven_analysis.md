# Table 5: Analytic Break-Even Bandwidth Analysis Across Workload Tiers (Total-T_CPU Medians)

| tier | record_count | raw_kb | pair | pair_id | size_saved_bytes | extra_processing_ms | breakeven_bandwidth_mbps | status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1_5rec | 5 | 4.26 | JSON vs GZIP-JSON | json_vs_json_gzip | 2803.0 | 0.1879 | 119.34 | VALID_CROSSOVER |
| T1_5rec | 5 | 4.26 | JSON vs MessagePack | json_vs_messagepack | 250.0 | -0.151 | nan | DOMINANT_B (smaller & faster processing) |
| T1_5rec | 5 | 4.26 | MessagePack vs GZIP-JSON | messagepack_vs_json_gzip | 2553.0 | 0.3389 | 60.27 | VALID_CROSSOVER |
| T1_5rec | 5 | 4.26 | JSON vs MessagePack+GZIP | json_vs_messagepack_gzip | 2550.0 | 0.0812 | 251.23 | VALID_CROSSOVER |
| T1_5rec | 5 | 4.26 | JSON vs Zstd-JSON | json_vs_json_zstd | 2791.0 | 0.0755 | 295.93 | VALID_CROSSOVER |
| T1_5rec | 5 | 4.26 | orjson vs GZIP-JSON | json_orjson_vs_json_gzip | 2803.0 | 0.3851 | 58.22 | VALID_CROSSOVER |
| T1_5rec | 5 | 4.26 | orjson vs Zstd-JSON | json_orjson_vs_json_zstd | 2791.0 | 0.2727 | 81.88 | VALID_CROSSOVER |
| T1_5rec | 5 | 4.26 | orjson vs MessagePack+GZIP | json_orjson_vs_messagepack_gzip | 2550.0 | 0.2784 | 73.26 | VALID_CROSSOVER |
| T2_25rec | 25 | 22.91 | JSON vs GZIP-JSON | json_vs_json_gzip | 18474.0 | 0.6465 | 228.59 | VALID_CROSSOVER |
| T2_25rec | 25 | 22.91 | JSON vs MessagePack | json_vs_messagepack | 1193.0 | -0.5716 | nan | DOMINANT_B (smaller & faster processing) |
| T2_25rec | 25 | 22.91 | MessagePack vs GZIP-JSON | messagepack_vs_json_gzip | 17281.0 | 1.2182 | 113.49 | VALID_CROSSOVER |
| T2_25rec | 25 | 22.91 | JSON vs MessagePack+GZIP | json_vs_messagepack_gzip | 17589.0 | 0.1633 | 861.41 | VALID_CROSSOVER |
| T2_25rec | 25 | 22.91 | JSON vs Zstd-JSON | json_vs_json_zstd | 18389.0 | 0.4965 | 296.33 | VALID_CROSSOVER |
| T2_25rec | 25 | 22.91 | orjson vs GZIP-JSON | json_orjson_vs_json_gzip | 18474.0 | 1.4411 | 102.55 | VALID_CROSSOVER |
| T2_25rec | 25 | 22.91 | orjson vs Zstd-JSON | json_orjson_vs_json_zstd | 18389.0 | 1.291 | 113.95 | VALID_CROSSOVER |
| T2_25rec | 25 | 22.91 | orjson vs MessagePack+GZIP | json_orjson_vs_messagepack_gzip | 17589.0 | 0.9579 | 146.9 | VALID_CROSSOVER |
| T3_50rec | 50 | 45.62 | JSON vs GZIP-JSON | json_vs_json_gzip | 38214.0 | 1.4884 | 205.39 | VALID_CROSSOVER |
| T3_50rec | 50 | 45.62 | JSON vs MessagePack | json_vs_messagepack | 2429.0 | -1.2788 | nan | DOMINANT_B (smaller & faster processing) |
| T3_50rec | 50 | 45.62 | MessagePack vs GZIP-JSON | messagepack_vs_json_gzip | 35785.0 | 2.7673 | 103.45 | VALID_CROSSOVER |
| T3_50rec | 50 | 45.62 | JSON vs MessagePack+GZIP | json_vs_messagepack_gzip | 36758.0 | 0.1319 | 2229.45 | VALID_CROSSOVER |
| T3_50rec | 50 | 45.62 | JSON vs Zstd-JSON | json_vs_json_zstd | 37952.0 | 0.6176 | 491.61 | VALID_CROSSOVER |
| T3_50rec | 50 | 45.62 | orjson vs GZIP-JSON | json_orjson_vs_json_gzip | 38214.0 | 3.2349 | 94.5 | VALID_CROSSOVER |
| T3_50rec | 50 | 45.62 | orjson vs Zstd-JSON | json_orjson_vs_json_zstd | 37952.0 | 2.364 | 128.43 | VALID_CROSSOVER |
| T3_50rec | 50 | 45.62 | orjson vs MessagePack+GZIP | json_orjson_vs_messagepack_gzip | 36758.0 | 1.8784 | 156.55 | VALID_CROSSOVER |
| T4_125rec | 125 | 113.04 | JSON vs GZIP-JSON | json_vs_json_gzip | 97329.0 | 3.7088 | 209.94 | VALID_CROSSOVER |
| T4_125rec | 125 | 113.04 | JSON vs MessagePack | json_vs_messagepack | 6306.0 | -3.1248 | nan | DOMINANT_B (smaller & faster processing) |
| T4_125rec | 125 | 113.04 | MessagePack vs GZIP-JSON | messagepack_vs_json_gzip | 91023.0 | 6.8336 | 106.56 | VALID_CROSSOVER |
| T4_125rec | 125 | 113.04 | JSON vs MessagePack+GZIP | json_vs_messagepack_gzip | 94235.0 | 0.1174 | 6424.2 | VALID_CROSSOVER |
| T4_125rec | 125 | 113.04 | JSON vs Zstd-JSON | json_vs_json_zstd | 96963.0 | 1.2467 | 622.18 | VALID_CROSSOVER |
| T4_125rec | 125 | 113.04 | orjson vs GZIP-JSON | json_orjson_vs_json_gzip | 97329.0 | 7.6567 | 101.69 | VALID_CROSSOVER |
| T4_125rec | 125 | 113.04 | orjson vs Zstd-JSON | json_orjson_vs_json_zstd | 96963.0 | 5.1946 | 149.33 | VALID_CROSSOVER |
| T4_125rec | 125 | 113.04 | orjson vs MessagePack+GZIP | json_orjson_vs_messagepack_gzip | 94235.0 | 4.0652 | 185.45 | VALID_CROSSOVER |
| T5_250rec | 250 | 228.08 | JSON vs GZIP-JSON | json_vs_json_gzip | 198506.0 | 5.9787 | 265.62 | VALID_CROSSOVER |
| T5_250rec | 250 | 228.08 | JSON vs MessagePack | json_vs_messagepack | 12625.0 | -5.8065 | nan | DOMINANT_B (smaller & faster processing) |
| T5_250rec | 250 | 228.08 | MessagePack vs GZIP-JSON | messagepack_vs_json_gzip | 185881.0 | 11.7851 | 126.18 | VALID_CROSSOVER |
| T5_250rec | 250 | 228.08 | JSON vs MessagePack+GZIP | json_vs_messagepack_gzip | 192635.0 | 0.3653 | 4218.67 | VALID_CROSSOVER |
| T5_250rec | 250 | 228.08 | JSON vs Zstd-JSON | json_vs_json_zstd | 197421.0 | 2.886 | 547.24 | VALID_CROSSOVER |
| T5_250rec | 250 | 228.08 | orjson vs GZIP-JSON | json_orjson_vs_json_gzip | 198506.0 | 13.7265 | 115.69 | VALID_CROSSOVER |
| T5_250rec | 250 | 228.08 | orjson vs Zstd-JSON | json_orjson_vs_json_zstd | 197421.0 | 10.6338 | 148.52 | VALID_CROSSOVER |
| T5_250rec | 250 | 228.08 | orjson vs MessagePack+GZIP | json_orjson_vs_messagepack_gzip | 192635.0 | 8.1131 | 189.95 | VALID_CROSSOVER |
| T6_500rec | 500 | 458.59 | JSON vs GZIP-JSON | json_vs_json_gzip | 401171.0 | 11.2757 | 284.63 | VALID_CROSSOVER |
| T6_500rec | 500 | 458.59 | JSON vs MessagePack | json_vs_messagepack | 25264.0 | -11.8399 | nan | DOMINANT_B (smaller & faster processing) |
| T6_500rec | 500 | 458.59 | MessagePack vs GZIP-JSON | messagepack_vs_json_gzip | 375907.0 | 23.1157 | 130.1 | VALID_CROSSOVER |
| T6_500rec | 500 | 458.59 | JSON vs MessagePack+GZIP | json_vs_messagepack_gzip | 389521.0 | 0.346 | 9007.57 | VALID_CROSSOVER |
| T6_500rec | 500 | 458.59 | JSON vs Zstd-JSON | json_vs_json_zstd | 402036.0 | 5.4032 | 595.26 | VALID_CROSSOVER |
| T6_500rec | 500 | 458.59 | orjson vs GZIP-JSON | json_orjson_vs_json_gzip | 401171.0 | 26.5249 | 120.99 | VALID_CROSSOVER |
| T6_500rec | 500 | 458.59 | orjson vs Zstd-JSON | json_orjson_vs_json_zstd | 402036.0 | 20.6523 | 155.74 | VALID_CROSSOVER |
| T6_500rec | 500 | 458.59 | orjson vs MessagePack+GZIP | json_orjson_vs_messagepack_gzip | 389521.0 | 15.5951 | 199.82 | VALID_CROSSOVER |
| T7_2000rec | 2000 | 1834.37 | JSON vs GZIP-JSON | json_vs_json_gzip | 1610311.0 | 44.1201 | 291.99 | VALID_CROSSOVER |
| T7_2000rec | 2000 | 1834.37 | JSON vs MessagePack | json_vs_messagepack | 101062.0 | -45.3521 | nan | DOMINANT_B (smaller & faster processing) |
| T7_2000rec | 2000 | 1834.37 | MessagePack vs GZIP-JSON | messagepack_vs_json_gzip | 1509249.0 | 89.4721 | 134.95 | VALID_CROSSOVER |
| T7_2000rec | 2000 | 1834.37 | JSON vs MessagePack+GZIP | json_vs_messagepack_gzip | 1564619.0 | 4.4429 | 2817.29 | VALID_CROSSOVER |
| T7_2000rec | 2000 | 1834.37 | JSON vs Zstd-JSON | json_vs_json_zstd | 1810697.0 | 15.2471 | 950.05 | VALID_CROSSOVER |
| T7_2000rec | 2000 | 1834.37 | orjson vs GZIP-JSON | json_orjson_vs_json_gzip | 1610311.0 | 106.6544 | 120.79 | VALID_CROSSOVER |
| T7_2000rec | 2000 | 1834.37 | orjson vs Zstd-JSON | json_orjson_vs_json_zstd | 1810697.0 | 77.7815 | 186.23 | VALID_CROSSOVER |
| T7_2000rec | 2000 | 1834.37 | orjson vs MessagePack+GZIP | json_orjson_vs_messagepack_gzip | 1564619.0 | 66.9772 | 186.88 | VALID_CROSSOVER |
