# 黄金、美元、城市规划、AI 日报配置

本分支保留上游 main，配置使用 Horizon v2.0 的 profiles、RSS 路由、评分、去重、分类配额机制。`data/config.daily-briefing.example.json` 是可复用示例；`profiles/urban-planning` 为专门编辑规则。市场报道复用 `finance-news`，AI 新模型、开发工具、智能体及 GIS/设计技术使用 `tech-news`。

独立运行时，在已安装并有授权凭据的 Horizon 工作区执行 `uv run horizon --config data/config.daily-briefing.example.json --hours 24`。配置中的 `OPENAI_API_KEY` 是环境变量名称，不包含真实凭据；默认不发送邮件、不发布网页、不启用 webhook，也不启用付费源。运行模型需根据实际授权选择。当前配置未执行在线 AI 运行。

黄金 XAU/USD、DXY、EUR/USD、USD/JPY、2Y/10Y 美债收益率等行情须另从可靠行情或官方渠道核对，不把新闻标题当报价；注明最近完成交易日、时间与口径。节假日无新行情时明示。城市规划新闻以自然资源部、住建部、国务院、地方自然资源主管部门原文为准，搜索聚合仅作线索。

AI 新闻优先核对官方发布、模型卡、GitHub release 和技术文档；区分正式发布、预览、灰度与社区传言，说明实际可用性和工作应用。
