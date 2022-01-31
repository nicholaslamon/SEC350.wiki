# Linux Logging

We messed around with time in the logs in Linux today. Was pretty easy to do with rsyslog and using logger to check the messages. Run `sudo vi /etc/rsyslog.conf/` and look just underneath the first big heading:

![image](https://user-images.githubusercontent.com/70776282/151827700-87aa8b95-99f6-45ef-9872-7ccba77cec0a.png)


Add a `#` before the underlined line, and that will log local messages with the timezone they are in. Reboot to see effects. :)

Easy peasy lemons get squeezed-y \o/