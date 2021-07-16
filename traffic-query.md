select * from hosts where name like '%GWN%';

select * from items where hostid =10473 and snmp_oid like '%ifHCInOctets%' and name like '%MNA%' ;

select * from trends_uint where itemid=99112;

select from_unixtime(clock),value_avg from trends_uint where itemid=99124;

# 무선GW ~ MNA IN
select ht.name,it.hostid, it.key_, from_unixtime(tu.clock),tu.itemid,round(tu.value_max/1024/1024/1024,2) from trends_uint tu, items it, hosts ht where it.itemid=tu.itemid and it.hostid=ht.hostid and tu.itemid in (select itemid from items where hostid in (10473, 10474) and snmp_oid like '%ifHCInOctets%' and name like '%MNA%') ;

# 무선GW ~ MNA IN_OUT
select ht.name,it.hostid, it.key_, from_unixtime(tu.clock),tu.itemid,round(tu.value_max/1024/1024/1024,2) from trends_uint tu, items it, hosts ht where it.itemid=tu.itemid and it.hostid=ht.hostid and tu.itemid in (select itemid from items where hostid in (10473, 10474) and snmp_oid like '%Octets%' and name like '%MNA%') ;

# 무선GW ~ MNA_MIA IN_OUT
select ht.name,it.hostid, it.key_, from_unixtime(tu.clock),tu.itemid,round(tu.value_max/1024/1024/1024,2) from trends_uint tu, items it, hosts ht where it.itemid=tu.itemid and it.hostid=ht.hostid and tu.itemid in (select itemid from items where hostid in (10473, 10474) and snmp_oid like '%Octets%' and (name like '%MNA%' or name like '%MIA%')) ;

# 서부산CSQ ~ MER OUT
select ht.name,it.hostid, it.name,it.key_, from_unixtime(tu.clock),tu.itemid,round(tu.value_max/1024/1024/1024,2) from trends_uint tu, items it, hosts ht where it.itemid=tu.itemid and it.hostid=ht.hostid and tu.itemid in (select itemid from items where hostid in (10511,10512) and (snmp_oid like '%ifHCOutOctets%' or key_ like '%ifHCOutOctets%') and name like '%MEN%') ;

# 서부산CSQ ~ MER IN_OUT
select ht.name,it.hostid, it.name,it.key_, from_unixtime(tu.clock),tu.itemid,round(tu.value_max/1024/1024/1024,2) from trends_uint tu, items it, hosts ht where it.itemid=tu.itemid and it.hostid=ht.hostid and tu.itemid in (select itemid from items where hostid in (10511,10512) and (snmp_oid like '%Octets%' or key_ like '%Octets%') and name like '%MEN%') ;

# 서부산NSN ~ NAT OUT
select ht.name,it.hostid, it.key_, from_unixtime(tu.clock),tu.itemid,round(tu.value_max/1024/1024/1024,2) from trends_uint tu, items it, hosts ht where it.itemid=tu.itemid
and it.hostid=ht.hostid and tu.itemid in (select itemid from items where hostid in (10518, 10519) and snmp_oid like '%ifHCOutOctets%' and name like 'Ether%NAT%') ;

# 서부산NSN ~ NAT IN_OUT
select ht.name,it.hostid, it.key_, from_unixtime(tu.clock),tu.itemid,round(tu.value_max/1024/1024/1024,2) from trends_uint tu, items it, hosts ht where it.itemid=tu.itemid
and it.hostid=ht.hostid and tu.itemid in (select itemid from items where hostid in (10518, 10519) and snmp_oid like '%Octets%' and name like 'Ether%NAT%') ;

# 서부산NSN ~ 무선GW/CSQ IN
select ht.name,it.hostid, it.key_, from_unixtime(tu.clock),tu.itemid,round(tu.value_max/1024/1024/1024,2) from trends_uint tu, items it, hosts ht where it.itemid=tu.itemid
and it.hostid=ht.hostid and tu.itemid in (select itemid from items where hostid in (10518, 10519) and snmp_oid like '%ifHCInOctets%' and (name like '%GWN%' or name like '%CSQ%'));

# 서부산NSN ~ 무선GW/CSQ IN_OUT
select ht.name,it.hostid, it.key_, from_unixtime(tu.clock),tu.itemid,round(tu.value_max/1024/1024/1024,2) from trends_uint tu, items it, hosts ht where it.itemid=tu.itemid
and it.hostid=ht.hostid and tu.itemid in (select itemid from items where hostid in (10518, 10519) and snmp_oid like '%Octets%' and (name like '%GWN%' or name like '%CSQ%'));

