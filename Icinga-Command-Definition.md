```
object CheckCommand "check_rs500" {
    command = [ "/opt/raumklima/start_check_rs500.sh" ]

    arguments = {
        "-c" = "$channel$"
        "--min-temp" = "$min_temp$"
        "--max-temp" = "$max_temp$"
        "--min-hum" = "$min_hum$"
        "--max-hum" = "$max_hum$"
        "--min-warn-temp" = "$min_warn_temp$"
        "--max-warn-temp" = "$max_warn_temp$"
        "--min-warn-hum" = "$min_warn_hum$"
        "--max-warn-hum" = "$max_warn_hum$"
    }
}
```