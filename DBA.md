




--Check xem máy nào ?ang lockdata
   select   c.owner,   c.object_name,   c.object_type,   b.sid,   b.serial#,
      'ALTER SYSTEM KILL SESSION ''' || b.sid || ', ' || b.serial# || ''';' AS KILL_COMMAND,
      b.status,
      b.osuser,
      b.machine
   from  
      v$locked_object a ,   v$session b,   dba_objects c
where 
      b.sid = a.session_id
and
     a.object_id = c.object_id; 
     
     
     
     
     
     
---Check câu l?nh SQL chi?m nhi?u th?i gian
SELECT    parsing_schema_name username,
     sql_fulltext sql,
     optimizer_cost cost,executions,
     ROUND (elapsed_time / executions / 1000000,2) AS "avg_time/exc(s)"
FROM gv$sqlarea
WHERE     optimizer_cost > 100
     AND last_load_time >= TRUNC (SYSDATE)
     AND executions > 1
     AND elapsed_time / executions/1000000 > 1
     AND parsing_schema_name NOT LIKE '%SYS%'
     ORDER BY optimizer_cost DESC;
     
     
----Tìm tác v? ?ang ch?y mãi không xong
SELECT 
   S.SID, S.SERIAL#, 
   'ALTER SYSTEM KILL SESSION ''' || S.SID || ', ' || S.SERIAL# || ''';' AS KILL_COMMAND,
   Q.SQL_TEXT
FROM GV$SESSION S, V$SQL Q
WHERE S.USERNAME IS NOT NULL
  AND S.STATUS = 'ACTIVE'
  AND S.SQL_ID IS NOT NULL
  AND Q.SQL_ID = S.SQL_ID;
  
  desc GV$SESSION;
  desc v$SQL;



----Tìm các SID ?ang x? d?ng bao nhiêu % CPU
SELECT   se.username, ss.sid, ROUND (value/100) "CPU Usage"
FROM 
    v$session se, v$sesstat ss, v$statname st
WHERE ss.statistic# = st.statistic#
   AND name LIKE '%CPU used by this session%'
   AND se.sid = ss.SID
   AND se.username IS NOT NULL
  
   ORDER BY value DESC;
   
---check session blocking

select 
   blocking_session, 
   sid, 
   serial#, 
   wait_class,
   seconds_in_wait
from 
   v$session
where 
   blocking_session is not NULL
order by 
   blocking_session;
   
--show query text 
 select a.sid,a.program,b.sql_text

from v$session a, v$sqltext b

where a.sql_hash_value = b.hash_value

and a.sid=14095
order by a.sid,hash_value,piece;
   

 ------check sesssion lock
 SELECT
   c.owner,
   c.object_name,
   c.object_type,
   b.sid,
   b.serial#,
   'ALTER SYSTEM KILL SESSION ''' || b.sid || ', ' || b.serial# || ''';' AS KILL_COMMAND,
   b.status,
   b.osuser,
   b.machine 
From
   v$locked_object a ,
   
   v$session b,
   dba_objects c
where
   b.sid = a.session_id
and
   a.object_id = c.object_id
   
and c.object_name not in ('AD_ROLE', 'AD_TAB', 'K_INDEX', 'R_REQUESTTYPE', 'AD_RECENTITEM', 'AD_CLIENT', 'AD_BROADCASTMESSAGE', 'AD_ORG', 'C_BPARTNER', 'AD_PROCESS' ,  'AD_ARCHIVE', 'AD_ATTACHMENT', 'AD_CHANGELOG', 'AD_COLUMN', 'AD_NOTE', 'AD_MESSAGE', 'AD_SESSION', 'AD_TABLE', 'AD_SEQUENCE', 'CM_WEBPROJECT', 'AD_WF_ACTIVITY', 'AD_WINDOW', 'AD_USER', 'C_DOCTYPE')
and b.status like 'ACTIVE'
--and b.sid = '1622'
--and b.machine = 'WORKGROUP\ABC'
--and b.machine = 'BVP_NT05'
--and c.object_name in ( 'HIS_SERVICE_MEDICTESTGROUP')
;
 --- xac dinh process va` sesssion 
 
 view desc v$process;
 select s.sid, s.serial#, p.spid, s.username, s.program FROM v$session s, v$process p
 Where p.addr = s.paddr and s.type !='BACKGROUND';
 
 
 
 
 select log_id, log_date, owner, job_name
from ALL_SCHEDULER_JOB_LOG
where job_name like 'RMAN_B%' and log_date > sysdate-2;
select log_id,log_date, owner, job_name, status, ADDITIONAL_INFO
from ALL_SCHEDULER_JOB_LOG where LOG_DATA = '28-WED-18'

desc ALL_SHEDULER_JOB_LOG;



---Query 10 bang du lieu lon nhat

SELECT * FROM
(select
SEGMENT_NAME,
SEGMENT_TYPE,
BYTES/1024/1024/1024 GB,
TABLESPACE_NAME
from
dba_segments
order by 3 desc ) WHERE
ROWNUM <= 50 ;

desc AD_CHANGELOG;



--- check last CPU applide in oracle 
col VERSION for a15;
col COMMENTS for a50;
col ACTION for a10;
set lines 500;
select ACTION,VERSION,COMMENTS,BUNDLE_SERIES from registry$history;

--- check d? li?u b?ng l?n nh?t 10 b?ng

SELECT * FROM
(select
SEGMENT_NAME,
SEGMENT_TYPE,
BYTES/1024/1024/1024 GB,
TABLESPACE_NAME
from
dba_segments
order by 3 desc ) WHERE
ROWNUM <= 10


-- check backup database


set linesize 500
col BACKUP_SIZE for a20
SELECT
INPUT_TYPE "BACKUP_TYPE",
--NVL(INPUT_BYTES/(1024*1024),0)"INPUT_BYTES(MB)",
--NVL(OUTPUT_BYTES/(1024*1024),0) "OUTPUT_BYTES(MB)",
STATUS,
TO_CHAR(START_TIME,'MM/DD/YYYY:hh24:mi:ss') as START_TIME,
TO_CHAR(END_TIME,'MM/DD/YYYY:hh24:mi:ss') as END_TIME,
TRUNC((ELAPSED_SECONDS/60),2) "ELAPSED_TIME(Min)",
--ROUND(COMPRESSION_RATIO,3)"COMPRESSION_RATIO",
--ROUND(INPUT_BYTES_PER_SEC/(1024*1024),2) "INPUT_BYTES_PER_SEC(MB)",
--ROUND(OUTPUT_BYTES_PER_SEC/(1024*1024),2) "OUTPUT_BYTES_PER_SEC(MB)",
--INPUT_BYTES_DISPLAY "INPUT_BYTES_DISPLAY",
OUTPUT_BYTES_DISPLAY "BACKUP_SIZE",
OUTPUT_DEVICE_TYPE "OUTPUT_DEVICE"
--INPUT_BYTES_PER_SEC_DISPLAY "INPUT_BYTES_PER_SEC_DIS",
--OUTPUT_BYTES_PER_SEC_DISPLAY "OUTPUT_BYTES_PER_SEC_DIS"
FROM V$RMAN_BACKUP_JOB_DETAILS
where start_time > SYSDATE -10
and INPUT_TYPE != 'ARCHIVELOG'
ORDER BY END_TIME DESC;


--Show session lock object
 SELECT c.owner, c.object_name, c.object_type, b.SID, b.serial#, b.status,
       b.osuser, b.machine,
          'alter system kill session '''
       || b.SID
       || ','
       || b.serial#
       || ''' IMMEDIATE;' AS kill_sta
  FROM v$locked_object a, v$session b, dba_objects c
 WHERE b.SID = a.session_id AND a.object_id = c.object_id;

ALTER system kill SESSION  '6670,13529';

ALTER system kill SESSION '14100,37687';

ALTER system kill SESSION '9418,14823';


----dbms_audit_mgmt clean_audit_trail tips
select * from dba_audit_mgmt_last_arch_ts;

select count(*) from aud$;

BEGIN
DBMS_AUDIT_MGMT.clean_audit_trail(
audit_trail_type => DBMS_AUDIT_MGMT.AUDIT_TRAIL_AUD_STD,
use_last_arch_timestamp => FALSE);
END;



SELECT l.sid, s.blocking_session blocker, s.event, l.type, l.lmode, l.request, o.object_name, o.object_type 
FROM v$lock l, dba_objects o, v$session s 
WHERE UPPER(s.username) = UPPER('&User') 
AND l.id1 = o.object_id (+) 
AND l.sid = s.sid 
ORDER BY sid, type;