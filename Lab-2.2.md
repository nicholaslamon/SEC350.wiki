## Pain and Suffering is the moral of the story with Graylog.

Not really, I just forgot to download java and thats why mine was working for 3 hours (not crying inside). 

https://docs.graylog.org/docs/centos

That is the link to the guide I used but the basis of it, is as follows...

# Download Java

`sudo yum install java-<version_number>-openjdk-headless.x86_64` where version num is whatever is up to date. I used 11.

# Download MongoDB

Mongo is easy, firstly `touch /etc/yum.repos.d/mongodb-org.repo` and add the following contents:



