# SQL
SQL Data Manipulation Projects

1.Attached s1MME

"select   a.reportdate,cell_id,b.ciname,mpt_attach_times,mpt_imsi,ATOM_attach_times,ATOM_imsi,Mytel_attach_times,Mytel_imsi
    from
    (
    select reportdate,cell_id,
    sum(case when substring(imsi,1,5)= '41401' then 1 else 0 end) as mpt_attach_times,
    count (distinct case when substring(imsi,1,5)='41401' then imsi end) as mpt_imsi,
    sum(case when substring(imsi,1,5)='41406' then 1 else 0 end) as ATOM_attach_times,
    count (distinct case when substring(imsi,1,5)='41406' then imsi end) as ATOM_imsi,
    sum(case when substring(imsi,1,5)='41409' then 1 else 0 end) as Mytel_attach_times,
    count (distinct case when substring(imsi,1,5)='41409' then imsi end) as Mytel_imsi
    from fact_pscp_s1mme 
    where reportdate='%s'
    and interface=5 and procedure_type=1
    group by reportdate,cell_id
    )a left join dim_ci_20240123 b on a.cell_id=b.ci limit 900000"

2.Province UserCnt-schedule 

" SELECT clttime,
    provincename,
    COUNT(DISTINCT imsi) AS user_number
    
FROM aggr_ds_flow_imsi_cell_hour_%s a

LEFT JOIN 
    dim_ci b ON a.cell_id = b.ci

GROUP BY 
    provincename,clttime"


3.Viber Traffic

"SELECT
    t.clttime,
    b.provincename,
    t.subservice_name,
    ROUND(SUM(t.ppb400401002) / 1024 / 1024 / 1024 / 1024, 2) AS ppc400401001
FROM (
    SELECT
        clttime,
        province_id,
        CAST(CONCAT(service_id, '`', subservice_id) AS CHAR(100)) AS subservice_name,
        SUM(ppb400401002) AS ppb400401002,
        SUM(ppb400401001) AS ppb400401001
    FROM aggr_ds_flow_service_scene_day_%s
    WHERE service_id = 13
      AND subservice_id = 2
    GROUP BY
        clttime,
        province_id,
        service_id,
        subservice_id
) t
LEFT JOIN dim_ci AS b
    ON t.province_id = b.province
GROUP BY
    t.clttime,
    b.provincename,
    t.subservice_name"
