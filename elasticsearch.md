#   Elasticsearch
```
注意
elasticsearch logstash  kibana的版本最好要一样
我这里是使用的Springboot版本2.0.1.RELEASE、SpringCloud版本Finchley.RC1

elasticsearch的版本与springboot有关系
compile "org.springframework.boot:spring-boot-starter-data-elasticsearch"

```


## 1.1、Elasticsearch安装windows
```
 解压即安装、JDK1.8+
 https://www.elastic.co/

```

## 1.2、 Centos7 下安装, 因为使用root用户不能启动elasticsearch,首先先新建一个新用户

- 创建新用户

```
groupadd elk          # 添加用户组
useradd -g elk elk    # 添加用户到指定用户组
passwd elk            # 为指定用户设置密码
su elk                #切换到elk用户下进行操作

```

- 进入自己目录，下载安装包

```

使用root修改一下文件夹的权限chmod 777

wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-5.6.8.tar.gz

```

- 启动elasticsearch 出现异常
```
OpenJDK 64-Bit Server VM warning: INFO: os::commit_memory(0x0000000085330000, 2060255232, 0) failed;

因为 elasticsearch5.0默认分配jvm空间大小为2g，修改jvm空间分配

# vim config/jvm.options
-Xms2g
-Xmx2g

修改为

-Xms512m
-Xmx512m




启动失败，检查没有通过，报错

[2018-05-18T17:44:59,658][INFO ][o.e.b.BootstrapChecks    ] [gFOuNlS] bound or publishing to a non-loopback address, enforcing bootstrap checks
ERROR: [2] bootstrap checks failed
[1]: max file descriptors [4096] for elasticsearch process is too low, increase to at least [65536]

[2]: max virtual memory areas vm.max_map_count [65530] is too low, increase to at least [262144]



[1]: max file descriptors [65535] for elasticsearch process is too low, increase to at least [65536]

编辑 /etc/security/limits.conf，追加以下内容；
* soft nofile 65536
* hard nofile 65536
此文件修改后需要重新登录用户，才会生效


[2]: max virtual memory areas vm.max_map_count [65530] is too low, increase to at least [262144]

编辑 /etc/sysctl.conf，追加以下内容：
vm.max_map_count=655360
保存后，执行：
sysctl -p

重新启动，成功。


bin/elasticsearch &


```


##  2、Elasticsearch-head安装、安装node

  - https://github.com/mobz/elasticsearch-head
  - npm install
  - npm run start
  - 访问 http://127.0.0.1:9100/

##  3、Elasticsearch集群配置,找到config中配置文件添加以下内容，效果如下图

![](image/12.png)


### 3.1 主（配置），需要指定master
```
#允许跨域-与elasticsearch-head访问需要跨域
http.cors.enabled: true
http.cors.allow-origin: "*"
#集群名称
cluster.name: eval

#指定master
node.name: master
node.master: true

#本机IP
network.host: 127.0.0.1

```

### 3.2 从（配置）
```
# 指定集群名称
cluster.name: eval
# 指定节点名称
node.name: node2

network.host: 127.0.0.1
http.port: 8200

# 这个配置找到master节点、主节点IP
discovery.zen.ping.unicast.hosts: [127.0.0.1]

```

# Logstash 安装运行配置 windows

- 解压即安装
- 配置说明

```
进入config目录新建一个conf文件、名字自定义logstash.conf

[root@izwz91m0zmp2dl48y7wizlz config]# vim logstash.conf

input {
    tcp {
        port => 4753
        codec => json
        type => "cloud-log"
    }
   file {
       path => "/usr/local/nginx/logs/nginx_log.log"
       codec => json
       start_position => "beginning"
       type => "nginx-log"
    }
}
filter {

    if [type] == "nginx-log"{
        mutate {
          convert => [ "status","integer" ]
          convert => [ "size","integer" ]
          convert => [ "upstreatime","float" ]
          remove_field => "message"
        }
       geoip {
          source => "ip"
       }
      #定义时间戳的格式
       date {
         match => [ "timestamp", "yyyy-MM-dd-HH:mm:ss" ]
         locale => "cn"
      }
   }
}



output {

 if [type] == "cloud-log"{
        elasticsearch {
           hosts => ["172.16.3.12:9200"]
           index => "cloud-log-%{+YYYY.MM.dd}"
        }
    }
    if [type] == "nginx-log"{
        elasticsearch {
           hosts => ["172.16.3.12:9200"]
           index => "acesslog-%{+YYYY.MM.dd}"
        }
    }
}



```
- 启动说明

```

  windows 下进入bin目录使用cmd命令即可启动

  logstash -f F:\elk\logstash-5.2.0\config\logstash.conf

  Linux 下进入bin目录

  ./logstash -f ../config/logstash.conf -d


```


# Kibana的使用

- 解压即安装
- 修改config目录中kibana.yml配置、关联需要展示的es数据
```
 elasticsearch.url: "http://localhost:9200"

```


# es 分页查询https://blog.csdn.net/garvey_wong/article/details/86624016
```java

 @Override
    public List<EsDosagePhase> findPhaseDosage(String startTime, String endTime, String feedId) {
        BoolQueryBuilder boolQuery = QueryBuilders.boolQuery();
        if (null != startTime && null != endTime){
            boolQuery.filter(QueryBuilders.rangeQuery("data_time.keyword").gte(startTime)
                    .lte(endTime));
            if (StringUtils.isNotEmpty(feedId)) {
                boolQuery.must(QueryBuilders.termQuery("feed_id.keyword", feedId));
            }
        }
        Pageable pageable = PageRequest.of(0, 10000);
        SearchQuery query = new NativeSearchQueryBuilder()
                .withQuery(boolQuery)
                .withPageable(pageable)
                .withSort(SortBuilders.fieldSort("data_time.keyword"))
                .build();
        List<EsDosagePhase> resultList = new ArrayList<>();
        ScrolledPage<EsDosagePhase> scroll = (ScrolledPage<EsDosagePhase>) esTemplate.startScroll(SCROLL_TIMEOUT, query, EsDosagePhase.class);
        log.info("查询总命中数：" + scroll.getTotalElements());
        while (scroll.hasContent()) {
            resultList.addAll(scroll.getContent());
            //取下一页，scrollId在es服务器上可能会发生变化，需要用最新的。发起continueScroll请求会重新刷新快照保留时间
            scroll = (ScrolledPage<EsDosagePhase>) esTemplate.continueScroll(scroll.getScrollId(), SCROLL_TIMEOUT, EsDosagePhase.class);
        }
        //及时释放es服务器资源
        esTemplate.clearScroll(scroll.getScrollId());
        return resultList.stream().sorted(Comparator.comparing(EsDosagePhase::getData_time)).collect(Collectors.toList());
    }

```



# 查询  ELK日志  分页  分组

```




package cn.com.larunda.rest;

import cn.com.larunda.resource.annotation.MsResource;
import cn.com.larunda.util.IConst;
import cn.com.larunda.util.TimeUtil;
import cn.com.larunda.vo.TopMessageVo;
import io.swagger.annotations.Api;
import io.swagger.annotations.ApiOperation;
import lombok.extern.slf4j.Slf4j;
import org.apache.commons.collections.map.MultiValueMap;
import org.elasticsearch.action.admin.indices.exists.indices.IndicesExistsRequest;
import org.elasticsearch.action.admin.indices.exists.indices.IndicesExistsResponse;
import org.elasticsearch.action.search.SearchRequestBuilder;
import org.elasticsearch.action.search.SearchResponse;
import org.elasticsearch.action.search.SearchType;
import org.elasticsearch.client.transport.TransportClient;
import org.elasticsearch.index.query.BoolQueryBuilder;
import org.elasticsearch.index.query.QueryBuilders;
import org.elasticsearch.search.SearchHit;
import org.elasticsearch.search.aggregations.AggregationBuilders;
import org.elasticsearch.search.aggregations.bucket.terms.Terms;
import org.elasticsearch.search.aggregations.bucket.terms.TermsAggregationBuilder;
import org.elasticsearch.search.sort.SortOrder;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

import java.util.ArrayList;
import java.util.Calendar;
import java.util.Comparator;
import java.util.List;
import java.util.Map;
import java.util.stream.Collectors;

/**
 * ELK日志, 实时监控
 *
 * @author yx
 * @version 1.0
 * @since 20-3-4下午2:08
 */
@Slf4j
@RestController
@Api(description = "ELK日志-实时监控")
@RequestMapping(IConst.API_BASE + "/log")
public class LogController {


    @Autowired
    private TransportClient transportClient;

    /**
     * 实时监控列表
     *
     * @param
     */
    @GetMapping("/search")
    @ApiOperation(value = "实时监控列表", tags = "ELK实时监控列")
    @MsResource()
    public JsonResult search(@RequestParam(name = "page", defaultValue = "0") int currentPage,
                             @RequestParam(name = "size", defaultValue = "20") int pageSize) {

        String index = getIndexName();
        //判断当月索引是否存在
        boolean exist = isExistIndex(index);
        List<Map<String, Object>> sourceList = new ArrayList<>();
        if (!exist) {
            return JsonResult.ok("查询成功", sourceList);
        }
        SearchRequestBuilder searchRequestBuilder = transportClient.prepareSearch(index);
        searchRequestBuilder.setSearchType(SearchType.QUERY_THEN_FETCH);
        //排序字段
        searchRequestBuilder.addSort("date.keyword", SortOrder.DESC);
        BoolQueryBuilder boolQuery = QueryBuilders.boolQuery();
        searchRequestBuilder.setQuery(QueryBuilders.matchAllQuery());
        searchRequestBuilder.setQuery(boolQuery);
        // 分页应用
        searchRequestBuilder.setFrom(currentPage).setSize(pageSize);
        // 执行搜索,返回搜索响应信息
        SearchResponse searchResponse = searchRequestBuilder.execute().actionGet();
        if (searchResponse.status().getStatus() == 200) {
            for (SearchHit searchHit : searchResponse.getHits().getHits()) {
                sourceList.add(searchHit.getSourceAsMap());
            }
        }
        return JsonResult.ok("查询成功", sourceList);
    }

    private boolean isExistIndex(String index) {
        IndicesExistsResponse inExists = transportClient.admin().indices().
                exists(new IndicesExistsRequest(index)).actionGet();
        return inExists.isExists();
    }


    /**
     * 报警TOP值
     *
     * @param topSize 显示top N 条数据
     * @param type
     */
    @GetMapping("/searchTop")
    @ApiOperation(value = "当日报警TOP", tags = "当日报警TOP")
    @MsResource()
    public JsonResult searchDayTop(@RequestParam(name = "top", required = false, defaultValue = "3") int top,
                                   @RequestParam(name = "type") String logStep) {
        String index = getIndexName();
        //判断当月索引是否存在
        boolean exist = isExistIndex(index);
        List<TopMessageVo> result = new ArrayList();
        if (!exist) {
            return JsonResult.ok("查询成功", result);
        }
        String startTime = null;
        String endTime = null;
        if (IConst.DAY.equals(logStep)) {
            startTime = TimeUtil.getStartTimeByDay();
            endTime = TimeUtil.getNextDayStartTime();
        }

        if (IConst.MONTH.equals(logStep)) {
            startTime = TimeUtil.getStartTimeByMonth();
            endTime = TimeUtil.getFirstDayOfNextMonth();
        }

        SearchRequestBuilder searchRequestBuilder = transportClient.prepareSearch(index);
        BoolQueryBuilder queryBuilder = new BoolQueryBuilder();
        queryBuilder.must(QueryBuilders.rangeQuery("date.keyword").gte(startTime).lt(endTime));
        queryBuilder.must(QueryBuilders.termQuery("level.keyword", "ERROR"));
        // 组装聚合条件，并且返回N条数据
        TermsAggregationBuilder aggr = AggregationBuilders.terms("aggCount").field("source.keyword").size(10000);
        searchRequestBuilder.setQuery(queryBuilder).setSize(0).addAggregation(aggr);
        SearchResponse response = searchRequestBuilder.execute().actionGet();
        Terms terms = response.getAggregations().get("aggCount");
        if (null == terms.getBuckets() || terms.getBuckets().size() == 0) {
            return JsonResult.ok("查询成功", result);
        }
        //取出TOP-N的服务
        MultiValueMap mailMap = new MultiValueMap();
        List<Long> countList = new ArrayList<>();
        for (Terms.Bucket entry : terms.getBuckets()) {
            mailMap.put(entry.getDocCount(), entry.getKeyAsString());
            countList.add(entry.getDocCount());
        }
        //去重排序
        List<Long> distinctList = (List<Long>) countList.stream()
                .distinct().collect(Collectors.toList());
        List<Long> sortList = (List<Long>) distinctList.stream()
                .sorted(Comparator.reverseOrder()).collect(Collectors.toList());
        for (int i = 0; i < sortList.size(); i++) {
            Long key = sortList.get(i);
            List<String> collect = (List<String>) mailMap.get(key);
            for (int j = 0; j < collect.size(); j++) {
                TopMessageVo topMess = new TopMessageVo();
                String msg = "服务【" + collect.get(j) + "】异常报警";
                topMess.setMessage(msg);
                topMess.setCount(key);
                int topNum = i + 1;
                topMess.setTop("Top " + topNum);
                result.add(topMess);
            }
            if (i >= top - 1) {
                break;
            }
        }
        return JsonResult.ok("查询成功", result);
    }

    private String getIndexName() {
        Calendar cal = Calendar.getInstance();
        int year = cal.get(Calendar.YEAR);
        int month = cal.get(Calendar.MONTH) + 1;
        String index;
        if (month < 10) {
            index = "micro-kafka-log-" + year + "-0" + month;
        } else {
            index = "micro-kafka-log-" + year + "-" + month;
        }
        return index;
    }


}




```
