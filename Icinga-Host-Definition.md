```
object Host "raumklima" {
    import "generic-host"
    address = "raumklima.mz.edelbluth.net"

    vars.rs500["Kanal 1"] = {
        channel = 1
        max_hum = 59
        max_warn_hum = 54
        min_warn_hum = 30
        min_temp = 14.0
        min_warn_temp = 16.0
    }

    vars.rs500["Kanal 2"] = {
        channel = 2
        max_hum = 59
        max_warn_hum = 54
        min_warn_hum = 30
        min_temp = 20.0
    }

    vars.rs500["Kanal 3"] = {
        channel = 3
        max_hum = 59
        max_warn_hum = 54
        min_warn_hum = 30
        min_temp = 18.0
        max_temp_warn = 24.0
    }

    vars.rs500["Kanal 4"] = {
        channel = 4
        max_hum = 59
        max_warn_hum = 54
        min_warn_hum = 30
        min_temp = 20.0
    }

    vars.rs500["Kanal 5"] = {
        channel = 5
        max_hum = 59
        max_warn_hum = 54
        min_warn_hum = 30
        min_temp = 20.0
    }

}
```