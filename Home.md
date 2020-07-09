Welcome to the ELK



ELK stack One of the most used for logging , where E stands for Elastic search , L for logstash and K for Kibana .
First we will talk about Logstash , 
for logging we need to first add log file in various Spring boot Project . We can keep only one Log file for all our services but its better that we keep different log file for different spring boot application , As there is already ninelepapoc which I have created , I have added 
3 log file instances for three services .

logging.file=supplier-ws.log
logging.file=product-ws.log
logging.file=order-ws.log


once this is done , and if you start springboot application , you will start seeing the logs getting generated 

Download logstash and keep in the folder you want to , I created ELK for mine .

Download and unzip Logstash
https://www.elastic.co/downloads/logstash
Note
Logstash can also be installed from our package repositories using apt or yum. 
2
Prepare a logstash.conf config file

3
Run bin/logstash -f logstash.conf

we need to write config file for logstash , "simple-config.conf", where I have mention 3 input and three o/p , 
then using command bin/logstash -f <config-filename> you can start the logstash , but it might fail as it will crib for elastic search 

input {
  file {
    type => "product-ws-log"
    path => "/home/nineleaps/product/Product/product-ws.log"
  }
    file {
    type =>  "supplier-ws-log"               
    path => "/home/nineleaps/product/supplier/supplier-ws.log"
  }
    file { 
    type => "order-ws-log"
    path => "/home/nineleaps/product/order/order-ws.log"
  }
  
}
output {
 if [type] == "product-ws-log"{
    elasticsearch {
    hosts => ["localhost:9200"]
    index => "product-ws-%{+yyyy.MM.dd}"
  }
}  else if [type] == "supplier-ws-log"{
    elasticsearch {
    hosts => ["localhost:9200"]
    index => "supplier-ws-%{+yyyy.MM.dd}"
  }
}  
else if [type] == "order-ws-log"{
    elasticsearch {
    hosts => ["localhost:9200"]
    index => "order-ws-%{+yyyy.MM.dd}"
  }
}   stdout {codec => rubydebug}
  }
download the elastic search and start it . 
1
https://www.elastic.co/downloads/elasticsearch
2
Run bin/elasticsearch (or bin\elasticsearch.bat on Windows)

3
Run curl http://localhost:9200/ or Invoke-RestMethod http://localhost:9200 with PowerShell


Once logstash and elastic search is up goto 
http://localhost:9200
http://localhost:9200/_cat
http://localhost:9200/_cat/indices
http://localhost:9200/product-ws-2020.07.09/_search?q=*
http://localhost:9200/product-ws-2020.07.09/_search?q=*&format&pretty
http://localhost:9200/product-ws-2020.07.09/_search?q=eureka
http://localhost:9200/product-ws-2020.07.09/_search?q=eureka&format&pretty

it is just querying the elastic search .

WE can use Kibana for data Visualisation  ::
 

1
Download and unzip Kibana
https://www.elastic.co/downloads/kibana


2
Open config/kibana.yml in an editor
 Set elasticsearch.hosts to point at your Elasticsearch instance
3
Run bin/kibana (or bin\kibana.bat on Windows)

4
Point your browser at http://localhost:5601

Once up , click on transform --> index pattern (use the index used during logstash config file )


Under Elastic search click on transform , you will see the index which you created , use this index to see your data 


Use Query from there :: example ::  message : eureka
