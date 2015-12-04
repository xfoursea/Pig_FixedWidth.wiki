This is an add-on to Lester's blog, "how do i load a fixed-width formatted file into hive? (with a little help from pig)".
https://martin.atlassian.net/wiki/pages/viewpage.action?pageId=21299205

Same sample data is used.

Pig Script:
`
REGISTER piggybank.jar;
register /usr/hdp/2.3.0.0-2557/hive-hcatalog/share/hcatalog/hive-hcatalog-core.jar;
register /usr/hdp/2.3.0.0-2557/hive-hcatalog/share/hcatalog/hive-hcatalog-pig-adapter.jar;

//loading in raw data
emp = LOAD '/user/root/emps-fixed.txt'
  USING org.apache.pig.piggybank.storage.FixedWidthLoader(
    '1-10, 11-30, 31-50, 51-70, 71-79', 'SKIP_HEADER',
    'emp_id: chararray, first_name: chararray, last_name: chararray, job_title: chararray, mgr_emp_id: chararray'
  );
  
// Output 1: hive table
STORE emp INTO 'emp_table' USING org.apache.hive.hcatalog.pig.HCatStorer();

//Output 2: FixedWidth file to be scp to external host
store emp into '/user/root/emps-str' USING org.apache.pig.piggybank.storage.FixedWidthStorer('1-10, 11-30, 31-50, 51-70, 71-79','NO_HEADER');
`

Note that default.emp_table should be created beforehand:
hive> create table default.emp_table(emp_id string, first_name string, last_name string, job_title string, mgr_emp_id string);

After Output1, you should be able to see:

hive> select * from emp_table;
OK
EMP-ID	FIRST-NAME	LASTNAME	JOB-TITLE	MGR-EMP-I
12301	Johnny	Begood	Programmer	12306
12302	Ainta	Listening	Programmer	12306
12303	Neva	Mind	Architect	12306
12304	Joseph	Blow	Tester	12308
12305	Sallie	Mae	Programmer	12306
12306	Bilbo	Baggins	Development Manager	12307
12307	Nuther	One	Director	11111
12308	Yeta	Notherone	Testing Manager	12307
12309	Evenmore	Dumbnames	Senior Architect	12307
12310	Last	Sillyname	Senior Tester	12308
Time taken: 1.176 seconds, Fetched: 11 row(s)

