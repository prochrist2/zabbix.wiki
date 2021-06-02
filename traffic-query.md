select * from hosts where name like '%GWN%';

select * from items where hostid =10473 and snmp_oid like '%ifHCInOctets%' and name like '%MNA%' ;

select * from trends_uint where itemid=99112;

select from_unixtime(clock),value_avg from trends_uint where itemid=99124;

select it.hostid, from_unixtime(tu.clock),tu.itemid,tu.value_avg from trends_uint tu, items it where it.itemid=tu.itemid and tu.itemid in (select itemid from items where hostid=10473 and snmp_oid like '%ifHCInOctets%' and name like '%MNA%') ;