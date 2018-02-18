```
apply Service for (rk => config in host.vars.rs500) {
    import "generic-service"
    check_command = "check_rs500"
    vars += config
}
```