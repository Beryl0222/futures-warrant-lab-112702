# 数据契约

每lot代表10实物吨，价格以分/吨计。品级A无升贴水，B每吨贴水100分。仓单必须在交割日之后仍有效，仓库冻结使尚未过户数量不可交割；已过户数量不受后来冻结影响。买方允许仓库集合是硬条件；preferredWarehouse若缺省不影响可行性。无法全满足时先按申报确认顺序保障会员，再比较提货成本，不能破坏先前已确认配对。保证金可用余额是违约扣付上限，违约金为未履约基价货款2%，其他欠付继续记录。转移报告可按仓单数量分段，不代表其他数量也完成。

session.json 的 entities 为初始登记资料，events 为按 sequence 送达的事实或用户请求。observedAt 是导入观察时间；业务生效时点取载荷中的 date、at、effective、block 等字段，不因数组位置改变这些时点。type 标识记录类别，payload 保留原始业务字段；请求不是已经发生的结果。例中回报用可读 instruction、request、trade、group 等关联键；实际执行可为请求生成稳定身份并在查询中返回映射。

金额和数量采用十进制整数字符串；业务协议明确的小数率、价格和风险值使用十进制字符串，不使用二进制浮点隐式改写输入。Bps为万分比，时间为UTC；未提供业务日期的报价在观察日生效。status中的pending或未知不等于失败，显式的done/paid/settled/accepted依其事件种类解释。

事件种类与载荷字段：
- submit_warrant：lots, warrant。
- pair_request：period。
- confirm：buyer, lots, seller。
- warehouse_hold：reason, scope, warehouse。
- replacement：expiry, grade, lots, original, owner, warehouse, warrant。
- price_consent：buyer, grade, premium。
- transfer_report：lots, status, warrant。
- bank_report：amount, buyer, status。
- deadline：at。

这些输入可复制并修改为新的独立会话；它们没有预存成交分配、决策结果或业务账目。

alternative.json 是独立会话，改变了一项实际输入事实；不要把两个会话合并成同一业务事件流。
