# Pain and Suffering is the moral of the story with Graylog.

Not really, I just forgot to download java and thats why mine was working for 3 hours (not crying inside). 

https://docs.graylog.org/docs/centos

That is the link to the guide I used but the basis of it, is as follows...

## Java

`sudo yum install java-<version_number>-openjdk-headless.x86_64` where version num is whatever is up to date. I used 11.

## MongoDB

Mongo is easy, firstly `touch /etc/yum.repos.d/mongodb-org.repo` and add the following contents:

![Screenshot_9](https://user-images.githubusercontent.com/70776282/151672141-e9ca76ae-ec1a-4837-b693-65036c60ce17.png)

Then install Mongo with `sudo yum install mongodb-org`.

Then enable, and start the `mongod.service` via `systemctl`.

## Elasticsearch

This is where Rubera got stuck but I didn't. Shits weird, don't ask me.

Firstly. run `rpm --import https://artifacts.elastic.co/GPG-KEY-elasticsearch` and then `touch /etc/yum.repos.d/elasticsearch.repo` and add the following:

![Screenshot_10](https://user-images.githubusercontent.com/70776282/151672144-30cebfde-8a67-4213-9e6d-eb6a3cfa9392.png)

Then install Elastic with `sudo yum install elasticsearch-oss`.

Edit the Elastic conf file (`/etc/elasticsearch/elasticsearch.yml`) and add the following two lines at the bottom of it:

`cluster.name: graylog`

`action.auto_create_index: false`

Now enable, and start `elasticsearch.service` with `systemctl`.

## Finally, Graylog

** MAKE SURE JAVA IS INSTALLED **

Install Graylog with `sudo rpm -Uvh https://packages.graylog2.org/repo/packages/graylog-4.2-repository_latest.rpm`

`sudo yum install graylog-server graylog-enterprise-plugins graylog-integrations-plugins graylog-enterprise-integrations-plugins`

Do this bit somewhere you can copy paste, but run `echo -n "Enter Password: " && head -1 </dev/stdin | tr -d '\n' | sha256sum | cut -d" " -f1` and enter a passphrase. This will encrypt it and you want to copy it and then paste it in the following locations.

Edit the `/etc/graylog/server/server.conf` and find `password_secret` and `root_password_sha2` and paste in that encrypted passphrase.

Scrolling down, we will find the `http_bind_address`, set this to your logging server (mine was 172.16.50.5). 

Finally, enable and start `graylog-server.service` with `systemctl` and you should be boolin.


# Web01 Logging

This part was hard for me because I've never worked with any type of logging. I still have no real concept of how I did it, but I found a place in Graylog that said I needed an index, and I copied Devin's picture:

![image](https://user-images.githubusercontent.com/70776282/151672594-9d9275f2-3d45-4188-affc-45548ecc40fa.png)


And then, go back to web01 and go into the `etc/rsyslog.d/sec350.conf` file and add the port (1514) onto the end of each of the lines.

Once done, restart rsyslog and log out and back in while Graylog is on. This should capture data similar to this:

![Screenshot_13](https://user-images.githubusercontent.com/70776282/151672682-b76b0314-3825-4b5b-8c27-3b76a7cf5e69.png)


And that's it, have fun.