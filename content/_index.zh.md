---
title: ''
date: 2022-10-24
type: landing

sections:
  - block: about.biography
    id: about
    content:
      title: 简介
      username: admin
  - block: markdown
    id: research
    content:
      title: 项目与奖励
      text: |-
        ### 人才项目

        **[浙江省科协青年人才托举培养项目](https://www.zast.org.cn/col/col1673860/art/2026/art_9e8ed16570ef4d5ca5ce4142852efd18.html)**\
        2026年11月入选，培养期为2027年至2029年，由浙江省声学学会组织实施。

        ### 主持项目

        **国家自然科学基金青年科学基金项目（C类）**\
        空芯光纤跨模态水声通信的光声耦合机制与分布式解调算法研究（批准号62601710）。已获批，执行期为2027年1月至2029年12月。

        **海洋精准感知技术全国重点实验室自主课题**\
        新型水下高灵敏度低频水听器（OSZ-2025PY17）。2026年1月至2027年12月，在研。

        ### 参与项目（技术骨干）

        **海南省重点研发项目**\
        海空跨域异构集群协同组网关键技术研究（[ZDYF2025GXJS010](https://doi.org/10.1109/JOE.2026.3679238)）。2025年2月至2027年2月，在研。

        **广东省海洋经济发展专项资金重点项目**\
        [通导融合芯片及海洋信息系统研发与产业化](https://nr.gd.gov.cn/attachment/0/499/499555/3993058.pdf#page=4)（粤自然资合〔2021〕32号）。2021年5月至2023年5月，已结题。

        **国家重点研发计划课题**\
        海洋监测网络应用终端设计与系统建设（[2018YFB1802303](https://www.telecomsci.com/cn/article/doi/10.11959/j.issn.1000-0801.2021149)）。2019年9月至2024年11月，已结题。

        ### 科研奖励

        **[2026年度中国造船工程学会科技进步一等奖](http://www.csname.org.cn/cms/news/1000194.html)**（拟授奖，已公示）\
        空海跨域光声多模态通信与自适应组网关键技术研究及应用（排名4/15）

        **[2025年度中国通信学会科学技术奖一等奖](https://px.china-cic.cn/Detail/24/6900/6900)**\
        高性能远程水声通信与跨域协同组网技术及应用（排名9/13）

        **[2023年度浙江省技术发明奖一等奖](https://apiv4.cst123.cn/cst/news/detail?id=1044585120964542464)**\
        轻量化高速中频水声通信技术与应用（排名4/6）
    design:
      columns: '2'
  - block: markdown
    id: service
    content:
      title: 服务与指导
      text: |-
        ### 学术服务

        2026年5月，在三亚举行的OCEANS 2026国际会议上担任[“水声遥测与通信1”分会场](https://program-sanya26.oceanstechnical.org/glance.cfm)主席。7月，受邀在苏州[“光与海”论坛](https://xxgk.ysu.edu.cn/info/1009/22450.htm)作报告《[非对准场景下的直接声学跨介质通信：信道建模与实验验证](/zh/publication/wang2026oceanscrossmedium/)》。

        曾为*The Journal of the Acoustical Society of America*、*IEEE Sensors Journal*、*IEEE Sensors Letters*、*IEEE Transactions on Intelligent Vehicles*、*International Journal of Communication Systems*和*Scientific Reports*审稿。

        ### 学生指导

        作为第一指导教师，指导研究生团队获第九届（2026）全国大学生嵌入式芯片与系统设计竞赛[FPGA创新设计赛道全国一等奖](http://www.fpgachina.cn/notice-details.html?id=62)。

        与瞿逢重教授共同指导的本科生科研训练项目《基于正交时延尺度空间调制的水声通信研究》获国家级立项。
    design:
      columns: '2'
  - block: collection
    id: posts
    content:
      title: 近期博文
      subtitle: ''
      text: ''
      count: 5
      filters:
        folders:
          - post
        author: ""
        category: ""
        tag: ""
        exclude_featured: false
        exclude_future: false
        exclude_past: false
        publication_type: ""
      offset: 0
      order: desc
    design:
      view: compact
      columns: '2'
  - block: collection
    id: featured
    content:
      title: 代表性论文
      count: 4
      filters:
        folders:
          - publication
        featured_only: true
    design:
      columns: '2'
      view: card
  - block: collection
    content:
      title: 近期论文与专利
      count: 8
      text: |-
        {{% callout note %}}
        按类型、年份或关键词[查看全部论文与专利](./publication/)。
        {{% /callout %}}
      filters:
        folders:
          - publication
        exclude_featured: true
    design:
      columns: '2'
      view: citation
  - block: contact
    id: contact
    content:
      title: 联系方式
      subtitle:
      text:
      email: sjyang@zju.edu.cn
      phone: +86 138 5995 0256
      address:
        street: 平澜路2118号A08-520
        city: 杭州
        region: 浙江
        postcode: '311215'
        country: 中国
        country_code: CN
      coordinates:
        latitude: '30.2636'
        longitude: '120.2993'
      autolink: true
    design:
      columns: '2'
---
