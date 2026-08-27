## 2026-08-W4：24-30

### 本周完成

**编码**

1. 开发：分类商品自定义排序技术方案设计（双表结构 + Redis 缓存 + ES 动态排序），8/24 完成方案评审 [技术方案评审纪要](https://bytedance.feishu.cn/docx/SE3CddQGuoUPxkx1CGGcEbXnnOd)
2. 开发：详情 bundle 新增 link_detail 字段，支持点击商品标题跳转对应商品页，推至 448 分支 [聊天记录](https://applink.feishu.cn/client/chat/open?chatId=7668141045691026374&position=92&mode=sidebar)
3. 联调：BOGO 二期 447 分支合并至 448，提交 feature PR，Frank.Zhu 合并至测试环境；与 OMS 完成联调 [聊天记录](https://applink.feishu.cn/client/chat/open?chatId=7668136495491845090&position=1&mode=sidebar)
4. 联调：礼品卡/优惠券接口优化，为优惠券使用接口补充 main_cart_id 参数，推至 448 分支 [聊天记录](https://applink.feishu.cn/client/chat/open?chatId=7668141045691026374&position=106&mode=sidebar)
5. 测试：BOGO 二期测试环境验证通过，通知测试介入 [聊天记录](https://applink.feishu.cn/client/chat/open?chatId=7668141045691026374&position=106&mode=sidebar)
6. FIX：优惠券支付 BUG 修复，本地自测验证通过 [聊天记录](https://applink.feishu.cn/client/chat/open?chatId=7675617007957494767&position=3&mode=sidebar)
7. FIX：排查 BOGO 子品尺码排序逻辑（先按标准尺码表匹配，未命中按添加顺序） [聊天记录](https://applink.feishu.cn/client/chat/open?chatId=7675617007957494767&position=3&mode=sidebar)

**协作**

1. 方案设计：8/24 组织并主持分类商品自定义排序技术方案评审会，确认乐观锁并发控制、全量覆盖写入、ES 动态权重方案 [技术方案评审纪要](https://bytedance.feishu.cn/docx/SE3CddQGuoUPxkx1CGGcEbXnnOd)
2. 方案设计：与 Wendy.Ding 对齐分类商品自定义排序需求边界（排序永久生效、搜索仅辅助定位不支持拖拽） [聊天记录](https://applink.feishu.cn/client/chat/open?chatId=7670477959697910712&position=31&mode=sidebar)
3. 需求评审：8/26 参加需求评审会，覆盖比价工具一期、优惠券指定商品优化、首页组件排序优化、会员续费得礼品二期、2 Token 兑换商品、PLP 埋点与 AB 实验共 6 项需求 [需求评审纪要](https://bytedance.feishu.cn/docx/Jg3vdl5TSovgZ4x5OCUcNvSunTf)
4. 转单：缺陷工单 LXIG-3665（Buy Now 结算页缺失 Coupons/Points/Gift Card 板块）转派 Star.Qi 跟进 [云效工单](https://devops.aliyun.com/projex/bug/LXIG-3665)[聊天记录](https://applink.feishu.cn/client/chat/open?chatId=7668141045691026374&position=106&mode=sidebar)
5. 其他：与 Frank.Zhu 确认 BOGO 秒杀冲突校验逻辑（过期秒杀可能重启，故全部未删除秒杀均参与校验） [聊天记录](https://applink.feishu.cn/client/chat/open?chatId=7668136495491845090&position=23&mode=sidebar)
6. 其他：与 Suzan.Leng 对齐满减/秒杀冲突提示展示方式（SKU 级冲突提示、多 SPU 逗号分隔） [聊天记录](https://applink.feishu.cn/client/chat/open?chatId=7675617007957494767&position=3&mode=sidebar)

### 沉淀

1. 经验：技术方案设计中，并发控制采用乐观锁，写入采用全量覆盖，后台商品数据统一走 ES，保证一致性与性能 [技术方案评审纪要](https://bytedance.feishu.cn/docx/SE3CddQGuoUPxkx1CGGcEbXnnOd)
2. 经验：与 AI 协作完成任务后，应主动沉淀过程中被忽略的点和改进点，形成自我进化闭环 [个人单聊](https://applink.feishu.cn/client/chat/open?chatId=7667788032036113336&position=31&mode=sidebar)
3. 教训：PHP 旧代码修改时，不要随意变更已有变量语义。现象：$couponInfo 在数组与布尔间变化，后续用布尔判断时空数组改变语义。示例：原代码 if (!$couponInfo || ...)，空数组被当作 false 导致逻辑错误。解决方案：新增独立错误变量 $couponErrorMsg，不改变原变量语义 [个人单聊](https://applink.feishu.cn/client/chat/open?chatId=7667788032036113336&position=31&mode=sidebar)
4. 教训：SQL 变更需分库执行并登记记录。现象：BOGO 二期 SQL 只写了通用 ALTER 语句，Hanbing.Liao 提醒需分 5 个库执行。解决方案：语句增加库名前缀，并在官网版本 SQL 记录表登记 [SQL变更通知群](https://applink.feishu.cn/client/chat/open?chatId=7374255840645431299&position=1520&mode=sidebar)

### 下周安排

| 优先级  | 项目                | 内容                 | 链接                                       | DDL   |
| ---- | ----------------- | ------------------ | ---------------------------------------- | ----- |
| P0   | 分类商品自定义排序         | 技术方案已评审通过，进入编码开发阶段 | [技术设计文档](https://pg6xd0yqgm.feishu.cn/wiki/PGU7w8QofihPZckNzBacuxA8neg) | 08-29 |
| P0   | BOGO 二期 + Buy Now | 上线跟进，关注线上告警与订单流转   | [DTC周会纪要](https://bytedance.feishu.cn/docx/RLDzdUNM5oJ0XDxx0ArcJxwmnze) | 08-28 |
| P1   | PLP 埋点与 AB 实验     | 整理需上报字段清单，参与专项评审   | [需求评审纪要](https://bytedance.feishu.cn/docx/Jg3vdl5TSovgZ4x5OCUcNvSunTf) | 待定    |
| P1   | 2 Token 兑换商品      | 完善取消兑换交互细节，下周一二次评审 | [需求评审纪要](https://bytedance.feishu.cn/docx/Jg3vdl5TSovgZ4x5OCUcNvSunTf) | 08-31 |