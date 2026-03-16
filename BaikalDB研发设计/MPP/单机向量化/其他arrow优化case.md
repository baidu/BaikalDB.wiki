# 其他arrow优化case

adpdisk-cm

整账户下载pv涨（scan 4M，cpu 1000），导致操作记录转储延迟，pb可以通过arrow优化

![图片](resources/其他arrow优化case_image_001.png)

![图片](resources/其他arrow优化case_image_002.png)

![图片](resources/其他arrow优化case_image_003.png)

SELECT (count(?)) FROM main_log WHERE ((((((userid = ?) && (optlevel = ?)) && (optcontent IN (?))) && (planid IN (?))) && (opttime >= ?)) && (opttime <= ?))

SELECT winfoid, unitid, planid, opttime, optcontent FROM main_log WHERE ((((((userid = ?) && (optlevel = ?)) && (optcontent IN (?))) && (planid IN (?))) && (opttime >= ?)) && (opttime <= ?)) ORDER BY opttime DESC LIMIT ?, ?

