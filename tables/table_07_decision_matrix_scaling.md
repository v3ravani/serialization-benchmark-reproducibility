# Table 7: Format Selection Decision Matrix Across Workload Tiers and Analytic Network Profiles

| Workload_Tier | Raw_KB | Network | Preferred_Format_or_Tie_Set | Is_Tie | Tie_Basis | Best_E2E_ms | CI95_Best_ms | JSON_E2E_ms | Gain_vs_JSON_Pct | Regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1_5rec | 4.26 | FAST | orjson | False | 10,000-resample paired bootstrap on 50 matched reps | 1.0764 | [1.0757, 1.0787] | 1.2737 | 15.49 | processing_bound |
| T1_5rec | 4.26 | MODERATE | orjson | False | 10,000-resample paired bootstrap on 50 matched reps | 15.3908 | [15.3901, 15.3927] | 15.588 | 1.27 | processing_bound |
| T1_5rec | 4.26 | SLOW | Zstd-JSON | False | 10,000-resample paired bootstrap on 50 matched reps | 51.5742 | [51.564, 51.5854] | 53.7315 | 4.02 | network_bound |
| T1_5rec | 4.26 | VERY_SLOW | Zstd-JSON | False | 10,000-resample paired bootstrap on 50 matched reps | 162.9142 | [162.904, 162.9255] | 185.1667 | 12.02 | network_bound |
| T2_25rec | 22.91 | FAST | orjson | False | 10,000-resample paired bootstrap on 50 matched reps | 1.3817 | [1.3809, 1.384] | 2.1763 | 36.51 | processing_bound |
| T2_25rec | 22.91 | MODERATE | MessagePack+GZIP | False | 10,000-resample paired bootstrap on 50 matched reps | 16.6218 | [16.6093, 16.718] | 17.8656 | 6.96 | network_bound |
| T2_25rec | 22.91 | SLOW | Tie (Zstd-JSON, GZIP-JSON) | True | 10,000-resample paired bootstrap on 50 matched reps | 55.5435 | [55.4972, 55.7678] | 69.7582 | 20.38 | network_bound |
| T2_25rec | 22.91 | VERY_SLOW | GZIP-JSON | False | 10,000-resample paired bootstrap on 50 matched reps | 191.5392 | [191.5312, 191.5829] | 338.6846 | 43.45 | network_bound |
| T3_50rec | 45.62 | FAST | orjson | False | 10,000-resample paired bootstrap on 50 matched reps | 1.8474 | [1.8433, 1.8711] | 3.5938 | 48.6 | processing_bound |
| T3_50rec | 45.62 | MODERATE | MessagePack+GZIP | False | 10,000-resample paired bootstrap on 50 matched reps | 18.1488 | [18.0695, 18.4259] | 20.9575 | 13.4 | network_bound |
| T3_50rec | 45.62 | SLOW | Zstd-JSON | False | 10,000-resample paired bootstrap on 50 matched reps | 59.8505 | [59.6277, 60.1147] | 89.5945 | 33.2 | network_bound |
| T3_50rec | 45.62 | VERY_SLOW | GZIP-JSON | False | 10,000-resample paired bootstrap on 50 matched reps | 221.7406 | [221.4189, 221.9756] | 525.9641 | 57.84 | network_bound |
| T4_125rec | 113.04 | FAST | orjson | False | 10,000-resample paired bootstrap on 50 matched reps | 3.3558 | [3.3387, 3.4817] | 7.3036 | 54.05 | processing_bound |
| T4_125rec | 113.04 | MODERATE | MessagePack+GZIP | False | 10,000-resample paired bootstrap on 50 matched reps | 22.2162 | [21.9336, 22.3616] | 29.6377 | 25.04 | network_bound |
| T4_125rec | 113.04 | SLOW | Zstd-JSON | False | 10,000-resample paired bootstrap on 50 matched reps | 71.6548 | [71.4481, 71.8026] | 147.9784 | 51.58 | network_bound |
| T4_125rec | 113.04 | VERY_SLOW | GZIP-JSON | False | 10,000-resample paired bootstrap on 50 matched reps | 306.4624 | [306.2758, 306.6488] | 1081.3856 | 71.66 | network_bound |
| T5_250rec | 228.08 | FAST | orjson | False | 10,000-resample paired bootstrap on 50 matched reps | 5.3632 | [5.2961, 5.5968] | 13.111 | 59.09 | processing_bound |
| T5_250rec | 228.08 | MODERATE | MessagePack+GZIP | False | 10,000-resample paired bootstrap on 50 matched reps | 28.8816 | [28.6718, 28.9879] | 43.9271 | 34.25 | network_bound |
| T5_250rec | 228.08 | SLOW | Zstd-JSON | False | 10,000-resample paired bootstrap on 50 matched reps | 92.0374 | [91.766, 92.1367] | 247.0881 | 62.75 | network_bound |
| T5_250rec | 228.08 | VERY_SLOW | GZIP-JSON | False | 10,000-resample paired bootstrap on 50 matched reps | 446.6292 | [446.476, 446.8343] | 2028.6986 | 77.98 | network_bound |
| T6_500rec | 458.59 | FAST | orjson | False | 10,000-resample paired bootstrap on 50 matched reps | 10.7505 | [10.4707, 11.0287] | 25.9997 | 58.65 | processing_bound |
| T6_500rec | 458.59 | MODERATE | MessagePack+GZIP | False | 10,000-resample paired bootstrap on 50 matched reps | 42.9951 | [42.7706, 43.2085] | 73.8108 | 41.75 | network_bound |
| T6_500rec | 458.59 | SLOW | Zstd-JSON | False | 10,000-resample paired bootstrap on 50 matched reps | 130.6964 | [130.3448, 130.9366] | 446.9221 | 70.76 | network_bound |
| T6_500rec | 458.59 | VERY_SLOW | Zstd-JSON | False | 10,000-resample paired bootstrap on 50 matched reps | 717.15 | [716.7984, 717.3901] | 3928.0349 | 81.74 | network_bound |
| T7_2000rec | 1834.37 | FAST | orjson | False | 10,000-resample paired bootstrap on 50 matched reps | 44.0387 | [43.6723, 46.3961] | 106.573 | 58.68 | processing_bound |
| T7_2000rec | 1834.37 | MODERATE | Zstd-JSON | False | 10,000-resample paired bootstrap on 50 matched reps | 126.2087 | [125.2561, 131.44] | 255.8173 | 50.66 | network_bound |
| T7_2000rec | 1834.37 | SLOW | Zstd-JSON | False | 10,000-resample paired bootstrap on 50 matched reps | 209.9498 | [208.9785, 215.6527] | 1643.2603 | 87.22 | network_bound |
| T7_2000rec | 1834.37 | VERY_SLOW | Zstd-JSON | False | 10,000-resample paired bootstrap on 50 matched reps | 797.361 | [796.4172, 803.0639] | 15267.6899 | 94.78 | network_bound |
