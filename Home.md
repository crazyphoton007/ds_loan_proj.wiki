> common_codes_corn <- intersect(unique(entry_dt_trait_0[entry_dt_trait_0$crops == "Corn",]$questioncode), 
+                                unique(trait_dt[trait_dt$crop == "Corn",]$questioncode))
> length(common_codes_corn)
[1] 3
> nrow(entry_dt_trait_0[entry_dt_trait_0$crops == "Corn",])
[1] 1910020
> nrow(entry_dt_trait_0[entry_dt_trait_0$crops == "Soybeans",])
[1] 910184
> # Filter the data to only have rows with question codes that are also in trait_dt
> filtered_entry_dt_trait_0 <- entry_dt_trait_0[entry_dt_trait_0$crops %in% c("Corn", "Soybeans") & 
+                                                   entry_dt_trait_0$questioncode %in% c(common_codes_corn, common_codes_soybeans),]
Error in .checkTypos(e, names_x) : 
  Object 'common_codes_soybeans' not found amongst answermethod, regional_hub, crop_material_stage, capacity_request_id, crops and 54 more
