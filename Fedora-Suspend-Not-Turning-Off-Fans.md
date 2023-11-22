[Source](https://discussion.fedoraproject.org/t/laptop-appears-to-sleep-but-not-suspend/77193)

command:

```sudo grubby --args="mem_sleep_default=deep" --update-kernel=ALL```

to reset:

```sudo grubby --remove-args="mem_sleep_default=deep" --update-kernel=ALL```