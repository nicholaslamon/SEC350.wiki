## Pain and Suffering is the moral of the story with Graylog.

Not really, I just forgot to download java and thats why mine was working for 3 hours (not crying inside). 

https://docs.graylog.org/docs/centos

That is the link to the guide I used but the basis of it, is as follows...

# Java

`sudo yum install java-<version_number>-openjdk-headless.x86_64` where version num is whatever is up to date. I used 11.

# MongoDB

Mongo is easy, firstly `touch /etc/yum.repos.d/mongodb-org.repo` and add the following contents:

![Screenshot_9](https://user-images.githubusercontent.com/70776282/151672141-e9ca76ae-ec1a-4837-b693-65036c60ce17.png)

Then install Mongo with `sudo yum install mongodb-org`.

Then enable, and start the `mongod.service` via `systemctl`.

# Elasticsearch

This is where Rubera got stuck but I didn't. Shits weird, don't ask me.

Firstly. run `rpm --import https://artifacts.elastic.co/GPG-KEY-elasticsearch` and then `touch /etc/yum.repos.d/elasticsearch.repo` and add the following:



