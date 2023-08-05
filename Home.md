> common_codes_soybeans <- intersect(unique(entry_dt_trait_0[entry_dt_trait_0$crops == "Soybeans",]$questioncode), 
+                                    unique(trait_dt[trait_dt$crop == "Soybeans",]$questioncode))
> length(common_codes_soybeans)
[1] 1
> 
> filtered_entry_dt_trait_0 <- entry_dt_trait_0[entry_dt_trait_0$crops %in% c("Corn", "Soybeans") & 
+                                                   entry_dt_trait_0$questioncode %in% c(common_codes_corn, common_codes_soybeans),]
> nrow(filtered_entry_dt_trait_0)
[1] 2820204
