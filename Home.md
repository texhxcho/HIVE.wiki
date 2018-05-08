Welcome to the HIVE wiki!

# 강의 자료
[강의pdf](https://elicestatic2.azureedge.net/api/file/e737da8ad25a4b208ec667ad37835130?sv=2017-04-17&sr=b&rscc=public%2C+max-age%3D10800&rscd=inline%3B+filename%3D%22Hive%25EB%25A5%25BC%2520%25ED%2599%259C%25EC%259A%25A9%25ED%2595%259C%2520%25EB%258D%25B0%25EC%259D%25B4%25ED%2584%25B0%2520%25EC%25B2%2598%25EB%25A6%25AC%2520%25EC%258B%25A4%25EC%258A%25B5_%25EA%25B0%2595%25EC%259D%2598%25EC%259E%2590%25EB%25A3%258C.pdf%22&rsct=application%2Fpdf&st=2018-05-08T02%3A50%3A00Z&se=2018-05-08T06%3A10%3A00Z&sp=r&spr=https&sig=sZxJc6bZrg5ofUbEE1otGbPft%2BFSdFpqHUrvmlz9qPU%3D&filename=Hive%EB%A5%BC+%ED%99%9C%EC%9A%A9%ED%95%9C+%EB%8D%B0%EC%9D%B4%ED%84%B0+%EC%B2%98%EB%A6%AC+%EC%8B%A4%EC%8A%B5_%EA%B0%95%EC%9D%98%EC%9E%90%EB%A3%8C.pdf)

# Hadoop 개요
structure - SQL => 그래야 optimization 을 할수 있다

#### hadoop 의 메인 컴포넌트
- HDFS
- MapReduce

최초 화두는 bandwidth 이었다, 즉 대용량 처리가 가능하냐에 촛점이 있었다
20대 하드디스크 X 0천대 => 1초당 1tera 데이터를 읽는 게 목표였음

단 문제점이 있는게 consistence 이슈가 있었음
기본 3 copy 가 권정인데 데이터 불일치가 생길수 있는데, 한번쓰면 바꾸지 못하도록 read only 로 하고 append 하는 방식으로 처리함으로 해결
이걸 해결하려는게 HBase, NoSQL 이며
HIVE 에서 최근 레코드 단위로 업데이트 할수 있게 되어 있음(acid)

hadoop 당시에는 disk 가 쌋고 5년 지나니 memory 가 싸서 나온게 spark 이다

hadoop 은 파일 갯수가 너무 많으면 효율이 떨어짐, 큰 파일일 수록 유리함

record 의 list 를 processing 하는것 중 분산 시스템에서 하는 방식이 MapReduce 이다

map 과 map 이 독립되어 있어야 한다(결합법칙이나 교환법칙이 둘다 성립해야 한다)
reduce - shuffle(repatition), reorganization 한다
         이 repatition 비용이 너무 비싸서 이걸 되도록 않하는게 optimization 임
		 네트웍 비용과 재정렬, 머지등이 일어나므로 굉장히 비싼 작업임 

### MapReduce 제약사항
프로그래밍 추상화가 너무 적었다, 상대적으로
- 즉 일일이 해줘야 함, 파일 인풋 아웃풋을 다 프로그래밍해야 해서(즉 데이터 엔지니어가 코딩을 해야 함)
- hive 와 pig 가 맞붙었는데 ansi sql 을 지원하는 hive 가 살아남게 됨, 기존 데이터 관리 툴과 통합이 쉬워서
- 반대급부로 표현력의 제한이 있다
- multi step 이라 관리 리소스가 너무 컷다
- Response Time 이 너무 길더라
- batch 형태라서 실시간 처리와 interactive 한 분석이 불가능(최소 10분이하로 도출할수 있는 분석 결과)
- disk base approach
- 최근에 쓴걸 최근에 쓰기 때문에 메모리를 활용하는게 spark, Tez 임

### SQL Hadoop
#### SQL in Hadoop : Hive
  SQL 을 날리면 MapReduce 로 translation 되는 것
  Batch 성
  long query
  fact to fact join : Demension 테이블은 상점, fact 테이블은 sales 테이블을 말함, bigdata 에서도 fact to fact join 은 주로 피한다
                      hive 는 권장은 아니지만 fact to fact join 이 가능하다

#### SQL on Hadoop : Presto
  impala(C++)
  hdfs 위에 존재하는 SQL, MapReduce 와 YARN 을 쓰지않고 쿼리를 사용함
  MPP(Massively Parallel Processing)는 서버 데몬이라 initialize 하는 시간이 없다, DBMS 와 같은 속도가 가능, interactive 함, 단 memory 를 너무 많이 들고 있다
  굉장히 큰 쿼리를 돌리지 않는게 좋다(죽어버림)
  
Hive, Presto 둘다 facebook 에서 만들었는데 google 에 있던 엔지니어들이 넘어간 것이다
in Hadoop 과 on Hadoop 은 상호보완관계 이다

최근 Hive2 는 interactive 한 기능이 제공되고 있다
Hive1.2 는 호환이 아주 잘되는 버전이라 아직도 널리 사용되고 있다

# 실습셋팅
VMWARE Guest OS 패스워드
teamsk/1111


### HiveMetastore


### HCatalog


### Hive Data Model
- database
- table : set of column
- Partition : 물리적으로 diretory  로 저장되어 path 가 다름(데이터 파일에 표시 되진 않음), performence 에서 최대 관심사
  partition 은 low cardinality 속성을 선택해야 함
- Buckets : join 을 빠르게 하기 위해, 특정 질의 결과가 빨라졌으면 좋겟다 할때(정형화가 가능할때) 성능 잇점을 위해 사용함


### Hive Data management
- managed table
  drop table 시 data 까지 날라감
- external table
  삭제시 meta 데이터만 날라감
  flume, kafka 로 데이터를 가져온 경우
  실수 방지용으로 모두 external table 을 만들기도 함

### Hive Data Type
- Nestable Collections
  struct
  array   :  정규형을 위반한거라고 보면 되는데, readOnly 라 어차피 상관 없을 듯, 정규형이어야 하는게 update 때문인데, 리스트면 join 할 필요가 없게 된다(join 을 회피함), fact to fact join 인데 응답속도가 빠를수 있게 된다
  map


# 실습
### hive cli 사용시 기본 설정
teamsk@teamsk-VirtualBox:~/Sparklab/apache-hive-2.3.3-bin/bin$ cat .hiverc 
set hive.cli.print.header=true;
set hive.cli.print.current.db=true;

### HIVE DDL
https://cwiki.apache.org/confluence/display/Hive/LanguageManual+DDL

~~~
hive (hivelab)> load data local inpath '/home/teamsk/Hivelab/pageview.csv' into table pageview;
~~~

~~~
hive (hivelab)> select * from pageview;
OK
pageview.viewtime	pageview.userid	pageview.page_url	pageview.referrer_url	pageview.ip
NULL	NULL	NULL	NULL	NULL
NULL	NULL	NULL	NULL	NULL
NULL	NULL	NULL	NULL	NULL
NULL	NULL	NULL	NULL	NULL
~~~

~~~
hive (hivelab)> truncate table pageview;
OK
Time taken: 0.401 seconds
hive (hivelab)> select * from pageview;
OK
Time taken: 0.139 seconds
~~~

~~~
hive (hivelab)> load data inpath '/user/teamsk/pageview.csv' into table pageview;
Loading data to table hivelab.pageview
OK
Time taken: 0.585 seconds
~~~

~~~
hive (hivelab)> select * from pageview;
OK
pageview.viewtime	pageview.userid	pageview.page_url	pageview.referrer_url	pageview.ip
NULL	NULL	NULL	NULL	NULL
NULL	NULL	NULL	NULL	NULL
NULL	NULL	NULL	NULL	NULL
NULL	NULL	NULL	NULL	NULL
Time taken: 0.155 seconds, Fetched: 4 row(s)
~~~

# 최신 BigData Eng. 이슈.
https://dataengweekly.com/

### DB connection configuration
~~~
jdbc:hive2://localhost:10000/
teamsk/teamsk
~~~

### beeline cli 를 사용해도 됨
~~~
teamsk@teamsk-VirtualBox:~/Sparklab/apache-hive-2.3.3-bin/bin$ ./beeline 
Enter username for jdbc:hive2://localhost:10000: teamsk
Enter password for jdbc:hive2://localhost:10000: ******
~~~


스키마 정의는 반드시 해야 한다
언제 정하냐의 차이일 뿐이다

~~~
LOAD DATA LOCAL INPATH '/home/teamsk/Hivelab/pageview_part1.tsv' OVERWRITE
INTO TABLE pageview_part PARTITION (dt='20150101', country='us');
~~~

임의에 디렉토리 만들고 put 해도 조회가 되지 않는다.
~~~
dfs -mkdir -p /user/hive/warehouse/hivelab.db/pageview_part/dt=20150101/country=china;
dfs -put /home/teamsk/Hivelab/pageview_part2.tsv /user/hive/warehouse/hivelab.db/pageview_part/dt=20150101/country=china/;
select * from hivelab.pageview_part;
~~~
왜 파시션 메타 정보가 없으므로, 아래와 같이 메타정보를 추가해 줘야 조회가 가능하다
~~~
alter table pageview_part ADD IF NOT EXISTS PARTITION(dt='20150101', country='china');
~~~

~~~
dfs -mkdir -p /user/hive/warehouse/hivelab.db/pageview_part/dt=20150101/country=korea;
dfs -put /home/teamsk/Hivelab/pageview_part3.tsv /user/hive/warehouse/hivelab.db/pageview_part/dt=20150101/country=korea/;
select * from pageview_part where dt='20150101' and country='korea';
~~~

이렇게 하면 당연히 조회 않되는데 아래 명령어를 통해 파시션을 복구하는 명령어를 날리는 방법으로 메타 정보를 수정하는 방식이 있음. 하지만 데이터가 너무 많으면 해당 명령어 수행시간이 너무 오래 걸리는 단점이 있음.

~~~
msck repair table pageview_part;
select * from pageview_part where dt='20150101' and country='korea'; -- 이제 조회됨
~~~

dynamic patitioning 기능이 있다
들어오는 데이터를 기반으로 알아서 partition 을 나눠주는 기능이 있는데, 일일이 나눠주지 않아도 되는 기능임
단 이때는 MapReduce 가 돌아가야 함. 이전에 alter table 로 partition 하는 방법은 MapReduce 가 돌아가진 않음.

~~~
alter table pageview_part_stg DROP IF EXISTS PARTITION(dt = '20150101');
select * from pageview_part_stg WHERE dt = '20150101';
~~~

굉장히 많이 쓰는 컬럼을 bucketting 을 한다. join 하는 속도를 높이기 위해서, 결국 shuffle 과 유사한 기능을 하는 것이 bucket 이다. reducer 가 머지 직전까지 작업한 것 = join key 가 정해져 있다
그렇지 않으면 낭비겠죠

### Bucket Table definition
- distributed by
- sorted by
- clustered by = distributed + sorted

#### Hive equi-join 만 가능

#### order by
HIVE 는 order by 를 전체로 하지는 않는다. 기본적으로 limit 를 사용한다
total order by 는 사용하지 않음
Hadoop 에서 order by 하게 되면 MapReduce 를 2번하게 되는데 첫번째는 분포조사를 한후 실제 sort 를 하게 된다

HIVE 의 경우 correlation query 는 아직 지원 않함, 현재 개발중

#### subquery

#### cogroup

#### View

#### CTAS
분석용으로 데이터를 말아놓는 테이블, temporary table 은 자신만 볼수 있는 것과 차별됨

#### Multiple inserts
SELECT 해서 INSERT 도 하고 File 로도 떨구고 할수 있다.
~~~
hive> FROM pageview_stg
INSERT OVERWRITE TABLE pageview_stable SELECT *
INSERT OVERWRITE DIRECTORY '/user/teamsk/
avg_viewtime' SELECT userid, avg(viewtime) GROUP BY
userid;
~~~


#### RLIKE
~~~
    Input | out rows
UDFS   1 vs 1
UDAF   n vs 1
UDTFs  1 vs n
PTFs   m vs n
~~~

### Operators

#### collect
collect_set 중복을 제거하고 
collect_list 중복 제거 없이 리스트를 출력

#### UDTFs
single input -> multiple output rows
array 로 된 파일을 group by 하기 위해서

#### LATERAL VIEW
array 를 다 펴서 볼수 있게 해주는 기능이므로 충분히 데이터를 줄여놓고 사용해야 함

#### macro
~~~
hive (hivelab)> CREATE TEMPORARY MACRO SIGMOID (x DOUBLE) 1.0 / (1.0 + EXP(-x));
hive (hivelab)> CREATE TEMPORARY FUNCTION numeric_range AS 'brickhouse.udf.collect.NumericRange';
hive (hivelab)> select * from (select 0, 1) t LATERAL  VIEW numeric_range(0, 100, 1) tb AS seq;

hive (hivelab)> select * from (select 0) t LATERAL VIEW numeric_range(0, 10, 1) tb AS seq;
~~~

#### Streamings
- 기본적으로 fork 해서 별도 process 를 띄워서 socket 통신하는 방식이므로 매우 느리다
- prototyping 할때이거나, python 라이브러리만 제공한다 할때 사용함

~~~
teamsk@teamsk-VirtualBox:~/Hivelab$ cat userid_referrer_url.py 
import sys
from urlparse import urlparse

for line in sys.stdin:
    line = line.strip()
    (userid, referrer_url) = line.split('\t')
    parsed_uri = urlparse(referrer_url)
    domain = '{uri.netloc}'.format(uri=parsed_uri)
    print '\t'.join([userid, domain])
~~~

~~~
hive> ADD FILE userid_referrer_url.py;
SELECT userid, count(distinct domain) AS n_domains FROM (SELECT
TRANSFORM (userid, referrer_url) USING 'python userid_referrer_url.py' AS
(userid, domain) FROM pageview_part) t1 GROUP BY userid;
~~~

#### WINDOWS
~~~
hive (hivelab)> select ticker, count(ticker) OVER (PARTITION BY ticker) as cnt FROM stocks limit 10;
~~~
performance better
~~~
hive (hivelab)> set hive.execution.engine=tez
~~~

~~~
SELECT ticker, date_, volumn_for_the_day, sum(volumn_for_the_day) OVER
(PARTITION BY ticker ORDER BY date_) AS running_total FROM stocks;
~~~

#### Data warehouse
- 온라인 transaction 을 처리하는 데이터가 아니다. 즉 운영중에 바로 사용하는게 아니다
- 특정 주제 범위를 가지고 모델링하는 것이다
- OLTP : 현재 운영에 촛점, 최신 데이터 위주로 가지고 처리, application 특성에 맞춰
- OLAP : 과거 모든 데이터를 다 가지고 처리, summary, aggregation, 분석에 유연한 구조로

#### Enterprise Data warehouse
- 전사 데이터를 수집해서 각 부서에 피드백 주는 방식

#### Data Mart
- 각 부서에서 Mart 를 구성하고 전사 데이터를 추가로 받아 구성하는 방식
- 네트웍 운영정보랑 고객 정보랑 join 할 필요가 없다


## Data modeling
#### Roll-up
- 도시 -> 국가로
- 더 큰 개념으로 그룹핑

#### Drill-down
- Roll-up 의 반대 개념
- 더 작은 개념으로 그룹핑

#### Slice and dice

#### GROUPING SET clause
~~~
hive (hivelab)> SELECT ss_sold_time_sk, ss_item_sk, SUM(ss_quantity) AS
              > sum_ss_quantity FROM store_sales GROUP BY ss_sold_time_sk,
              > ss_item_sk GROUPING SETS ( (ss_sold_time_sk, ss_item_sk), ss_item_sk);
~~~

#### Columnar
- compression 에 용이, 포맷이 숫자면 숫자 문자열이면 문자로 포멧이 같으므로

#### ORC


최신데이터는 잘게 쪼개서 저장하고 과거 데이터는 크게 크게 해서 union all 로 같이 보는게 하나의 방법이다

트랜잭션 설정이 된 테이블의 경우 업데이트를 하는 경우 원본 파일은 건드리지 않고 delta 파일을 따로 두고 조회할 때 merge 해서 보여준다


#### SQL on Hadoop
- Google Dremel
- Nested data 를 columnar 포맷으로 저장 : parquet 포맷
- 목적 : interactive, 응답속도를 빠르게 하기 위해

#### Presto
- Storage Connector : 기존 DBMS 커넥션을 모두 지원하는게 가장 큰 장점
- 이기종 DB 에서 데이터를 읽어다가 join 을 할 수 있음.
- Presto and Hive : Metastore 를 공유함
- HIVE 는 batch, Presto 는 응답속도 빨리 필요한 곳에 사용












