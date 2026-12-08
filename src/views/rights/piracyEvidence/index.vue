<template>
  <div :class="['piracy-evidence-container', { 'is-standalone': isStandalone }]">
    <vab-page-header
      description="关于付费版本被盗版、被抄袭，以及一次不得不公开的维权"
      :icon="['fas', 'shield-alt']"
      title="盗版取证"
    />

    <div class="stat-grid">
      <el-card v-for="(item, index) in statList" :key="index" class="stat-card" shadow="never">
        <div class="stat-inner">
          <div class="stat-icon" :style="{ backgroundColor: item.color }">
            <vab-icon :icon="['fas', item.icon]" />
          </div>
          <div class="stat-text">
            <div class="stat-value">{{ item.value }}</div>
            <div class="stat-label">{{ item.label }}</div>
          </div>
        </div>
      </el-card>
    </div>

    <el-alert
      class="key-alert"
      :closable="false"
      description="公开就公开吧，就算这套代码我们不卖了，这一口气也要争。"
      show-icon
      title="对方未经我方任何同意，为“证明”卖给医院的代码不是我们的代码，直接混淆视听，私自在自家网站公开破解教程与授权接口。"
      type="error"
    />

    <el-card class="detail-card" shadow="never">
      <div slot="header" class="card-header">
        <span class="card-title">事发经过（原文）</span>
        <el-tag size="small" type="info">未删改</el-tag>
      </div>
      <div class="article-body">
        <h2 class="article-title">关于付费版本的盗版、抄袭，与一次不得不说的维权</h2>
        <p v-for="(item, index) in articleParagraphs" :key="index" class="article-paragraph" v-html="item"></p>
      </div>
    </el-card>

    <el-card class="detail-card" shadow="never">
      <div slot="header" class="card-header">
        <span class="card-title">侵权主体</span>
        <el-tag size="small" type="danger">已完成取证</el-tag>
      </div>
      <el-descriptions :column="2" border>
        <el-descriptions-item label="涉事企业">湖南三某信息技术有限公司</el-descriptions-item>
        <el-descriptions-item label="企业地址">长沙高新开发区麓龙路</el-descriptions-item>
        <el-descriptions-item label="侵权产品">wit-ui（我方产品经 AI 改造后更名）</el-descriptions-item>
        <el-descriptions-item label="演示地址">wit-ui.com（举报时截图留证，现已删除）</el-descriptions-item>
        <el-descriptions-item label="中标金额">140.0000000 万元</el-descriptions-item>
        <el-descriptions-item label="公告日期">2025-12-23（中国政府采购网）</el-descriptions-item>
        <el-descriptions-item label="涉事项目">中山大学附属第一医院智慧药学服务平台—抗肿瘤药物专项智能管理系统项目</el-descriptions-item>
        <el-descriptions-item label="项目编号">M4400000707532728</el-descriptions-item>
        <el-descriptions-item label="软件著作权">已使用我方代码申请并获通过</el-descriptions-item>
        <el-descriptions-item label="沟通结果">知情但拒不承认；仅爱尔眼科作出回复</el-descriptions-item>
        <el-descriptions-item label="后续侵权">未经同意，在自有网站公开破解教程与授权接口</el-descriptions-item>
        <el-descriptions-item label="盗版使用方">未向我方付过任何费用，为向医院自圆其说，以上家公司的购买记录主张"已购买"，并反过来指控我方造谣</el-descriptions-item>
        <el-descriptions-item label="证据留存">已保留大量未公开证据，防止对方反诉诬陷</el-descriptions-item>
      </el-descriptions>
    </el-card>

    <el-card class="detail-card" shadow="never">
      <div slot="header" class="card-header">
        <span class="card-title">已发现的采购单位</span>
        <span class="card-subtitle">共 {{ unitList.length }} 家，来源见备注</span>
      </div>
      <el-table :data="unitList" stripe>
        <el-table-column label="序号" type="index" width="70" />
        <el-table-column label="单位名称" prop="name" show-overflow-tooltip />
        <el-table-column label="线索来源" prop="source" show-overflow-tooltip width="320" />
      </el-table>
    </el-card>

    <el-card class="detail-card" shadow="never">
      <div slot="header" class="card-header">
        <span class="card-title">证据截图</span>
        <span class="card-subtitle">共 {{ evidenceList.length }} 张，点击可查看原图</span>
      </div>
      <!-- 用 CSS Grid 代替 el-row/el-col：卡片高度不一致时也不会出现留白或错位 -->
      <div class="evidence-grid">
        <div v-for="item in evidenceList" :key="item.id" class="evidence-item">
          <div class="evidence-title">{{ item.title }}</div>
          <div :class="['evidence-thumb', { 'is-tall': item.tall }]">
            <el-image
              :fit="item.tall ? 'cover' : 'contain'"
              :preview-src-list="[item.full || item.src]"
              :src="item.src"
              class="evidence-image"
            />
          </div>
          <div class="evidence-desc">{{ item.desc }}</div>
        </div>
      </div>
    </el-card>

    <el-card class="detail-card legal-card" shadow="never">
      <div slot="header" class="card-header">
        <span class="card-title">私自公开破解他人授权接口，要承担什么</span>
        <el-tag size="small" type="danger">已固证</el-tag>
      </div>
      <div class="legal-lead">
        卖一份破解版，影响的是卖出去的那几份；
        <strong class="legal-strong">把破解教程和授权接口公开到自家网站上，等于向不特定公众永久开放一道后门</strong>
        ，损害后果按“全部潜在授权流失”计算。同一行为会同时落进著作权、商业秘密、计算机信息系统三条追责路径，民事、行政、刑事可以并行。
      </div>
      <div class="legal-list">
        <div v-for="(item, index) in legalList" :key="index" class="legal-row">
          <div class="legal-type">{{ item.type }}</div>
          <div class="legal-content">
            <div class="legal-act">{{ item.act }}</div>
            <div class="legal-basis">{{ item.basis }}</div>
            <div class="legal-result">{{ item.result }}</div>
          </div>
        </div>
      </div>
      <div class="legal-notes">
        <div v-for="(item, index) in legalNotes" :key="index" class="legal-note">
          <span class="legal-note-index">{{ index + 1 }}</span>
          <div class="legal-note-text" v-html="item"></div>
        </div>
      </div>
      <div class="legal-footer">{{ legalFooter }}</div>
    </el-card>

    <el-card class="detail-card" shadow="never">
      <div slot="header" class="card-header">
        <span class="card-title">事件时间线</span>
      </div>
      <el-timeline>
        <el-timeline-item v-for="(item, index) in timelineList" :key="index" :timestamp="item.timestamp" placement="top">
          <div class="timeline-title">{{ item.title }}</div>
          <div class="timeline-desc">{{ item.desc }}</div>
        </el-timeline-item>
      </el-timeline>
    </el-card>

    <el-alert
      :closable="false"
      description="本页内容仅用于维权举证与内部留档，涉及自然人信息的部分已做遮挡处理。"
      show-icon
      title="使用说明"
      type="warning"
    />
  </div>
</template>

<script>
  import VabPageHeader from '@/components/VabPageHeader'

  const highlight = (text) => `<strong style="color:#d32f2f">${text}</strong>`

  export default {
    name: 'PiracyEvidence',
    components: {
      VabPageHeader,
    },
    computed: {
      // 对外公开地址（/piracy-evidence）不带后台布局，需要自己补齐页边距与背景
      isStandalone() {
        return this.$route.name === 'PiracyEvidencePublic'
      },
    },
    data() {
      return {
        statList: [
          { label: '中标金额', value: '140 万元', icon: 'money-bill-wave', color: '#d93025' },
          { label: '已发现采购单位', value: '12 家', icon: 'hospital', color: '#1a73e8' },
          { label: '取证截图', value: '15 张', icon: 'images', color: '#188038' },
          { label: '正版授权售价', value: '¥1399', icon: 'tag', color: '#f9ab00' },
        ],
        articleParagraphs: [
          '这么多年来，为了让付费产品能卖出去，面对盗版软件，我们不得不睁一只眼闭一只眼，甚至给很多盗版商家付费让他们下架。从付费软件诞生的那一天起，我们累计发现至少上百次盗版、破解软件在第三方平台销售的问题，多发生在闲鱼、小红书、掘金、CSDN、Dcloud。其中 CSDN 、Dcloud 处理得比较快，提交证据就可以下架盗版；闲鱼和小红书就没有那么友好了，经常提示"证据不足"。',
          '在我们的不懈努力之下，在第三方平台终于下架了大量的盗版软件，但同时也受到了这些盗版商家的报复——他们眼看自己的盗版卖不出去，就开始免费分享出去，夹带自己的私货，加上自己的"授权服务"重新收费，更有甚至冒充我们的名义故意与其他开源作者制造对立，拉高踩低，对我们造成了更大的损失。于是为了产品继续卖得出去，我们只能忍气吞声，被迫加入一些防盗版措施。但这些代码会影响阅读，违背我们的初心，但为了活下去，我们只能如此。',
          '在我们维权的同时，我们发现不止我们一家的软件深受盗版的影响：帆软、JNPF、layuiadmin 等等各种付费软件，都在闲鱼上以 3-5 元的价格对外销售，要知道他们可是售价几千几万付出了巨大人力维护的项目。我发现这些比我们更知名的产品，面对盗版依旧无能为力。',
          `直到 2026 年，我们收到一封来自湖南的匿名举报信：${highlight(
            '我们 1399 元的产品，被人用 AI 修改后改名叫 wit-ui，被一家名为三某信息技术有限公司的企业卖给医院，卖了 140 多万。'
          )}`,
          '我们尝试与他们交涉。我以为公司不知情，没想到他们知情且拒不承认，并删除演示地址和相关服务。还好举报者给我们附上了地址，我们截图了一部分。一开始我们是不信的，打开一看，发现竟然是真的。',
          `我们继续深入了解后发现，${highlight(
            '这个盗版项目的发布者，竟然是我们长久以来免费帮助的一名网友。很多年前，他以一个求学者的姿态，天天向我们的开发人员免费提问问题，我们对他毫无保留，结果在他学成之后，背后插刀。'
          )}更可笑的是，这个产品不止卖给了一家医院。我们已发现的医院和公司有：中山大学附属第一医院、爱尔眼科、中南大学湘雅医院、恒昌医药集团、益丰大药房、桃源县人民医院、暨南大学附属顺德医院（顺德第二人民医院）、广东医科大学附属医院、长沙市第四医院（长沙市中西医结合医院）、祈福医院、广东省第一荣军优抚医院、湛江中心人民医院（广东医科大学附属湛江中心医院），等等。`,
          '在我们尝试沟通后，只获得了爱尔眼科的回复，他们起码关注了这件事情，其余的我只能呵呵了。三某公司用我们的代码申请了软件著作权，并且获得了通过，卖给了这么多家医院，其实挺佩服的，正版软件好几年的总收入都没盗版一个项目赚的多，为了防止他们反咬一口说我们诬陷他们，我们特意保留了很多未公开的证据。',
          `${highlight(
            '在我们与他们交涉之后，对方未经我方任何同意，为了证明卖给医院的代码不是我们的代码，直接混淆视听，私自在自家网站上公开破解教程和授权接口。'
          )}公开就公开吧，反正这套代码我们已经不卖了——但就算不卖了，这一口气我们也要争。`,
          `${highlight(
            '更荒唐的是这家公司的员工所在的公司：他们并没有向我们付过任何费用，为了跟医院自圆其说，却拿着上家公司的购买记录来证明自己"买过"，如今还要反过来告我们造谣。'
          )}`,
          '直到今天才敢公开这些事情，是因为 AI 的发展一日千里，盗版和复刻别人的产品就显得更为简单和容易。我们今天已经不怕受到盗版的影响了，也不会再对盗版忍气吞声了，因为我们已经活不下去了。',
          `${highlight(
            '其实我已经想好了接下来的剧本了，该公司会紧急开通AI编程最高等级会员，全面复刻修改重写正版项目的代码，发布一个新版本，覆盖所有提交记录，和服务器部署记录，然后证明自己没有盗版也没有抄袭骗钱，当然也可能无所谓装都不装，反正钱已经到手了。'
          )}`,
          '哈哈哈，但走之前，有些话不吐不快，江湖路远，各位珍重。',
        ],
        unitList: [
          { name: '中山大学附属第一医院', source: '某某采购网中标公告（140 万元）' },
          { name: '爱尔眼科', source: '沟通回复（唯一作出回复的机构）' },
          { name: '中南大学湘雅医院', source: 'wit-ui 官网客户墙' },
          { name: '恒昌医药集团', source: 'wit-ui 官网客户墙' },
          { name: '益丰大药房', source: 'wit-ui 官网客户墙' },
          { name: '桃源县人民医院', source: 'wit-ui 官网客户墙' },
          { name: '暨南大学附属顺德医院（顺德第二人民医院）', source: 'wit-ui 官网客户墙' },
          { name: '广东医科大学附属医院', source: 'wit-ui 官网客户墙' },
          { name: '长沙市第四医院（长沙市中西医结合医院）', source: 'wit-ui 官网客户墙' },
          { name: '祈福医院', source: 'wit-ui 官网客户墙' },
          { name: '广东省第一荣军优抚医院', source: 'wit-ui 官网客户墙' },
          { name: '湛江中心人民医院（广东医科大学附属湛江中心医院）', source: 'wit-ui 官网客户墙' },
        ],
        evidenceList: [
          {
            id: 1,
            title: '图 1 · 中标公告',
            desc: '某某采购网公示，供应商为湖南三某信息技术有限公司，中标金额 140.0000000 万元',
            src: require('@/assets/evidence/1.jpg'),
          },
          {
            id: 2,
            title: '图 2 · 官网客户墙',
            desc: 'wit-ui.com/introduction.html 展示的"客户"logo 墙，与本页采购单位名单基本对应',
            src: require('@/assets/evidence/2.jpg'),
          },
          {
            id: 3,
            title: '图 3 · 盗版系统后台',
            desc: '登录身份显示为"三某管理员"，功能模块与我方产品一一对应',
            src: require('@/assets/evidence/3.jpg'),
          },
          {
            id: 4,
            title: '图 4 · 盗版系统后台（另一页）',
            desc: '同一套系统的另一个页面，页面结构、交互与我方产品一致',
            src: require('@/assets/evidence/4.jpg'),
          },
          {
            id: 5,
            title: '图 5 · 当事人自述改动代码',
            desc: '"没有关系，他们的代码我从头到尾改了一遍""90% 都是自己改过的"',
            src: require('@/assets/evidence/5.jpg'),
          },
          {
            id: 6,
            tall: true,
            title: '图 6 · 当事人对源码来源的答复',
            desc: '先称"我也是别人发给我的"，被追问后改口"破解版 到处都有""咸鱼买的""网友发的"——即承认并非自正规渠道购买',
            src: require('@/assets/evidence/thumb/6.jpg'),
            full: require('@/assets/evidence/6.jpg'),
          },
          {
            id: 7,
            tall: true,
            title: '图 7 · 破解手法',
            desc: '"打包，注释掉这个插件就可以打包了""它的防盗确实简单了点"；并称破解点"大大小小 10 几个地方"',
            src: require('@/assets/evidence/7.jpg'),
          },
          {
            id: 8,
            tall: true,
            title: '图 8 · 破解讨论记录（与图 7 同源的另一份截图）',
            desc: '同一段对话另行留存的一份记录，内容与图 7 一致，用于固定取证时间与发送方',
            src: require('@/assets/evidence/8.jpg'),
          },
          {
            id: 9,
            tall: true,
            title: '图 9 · 群内传播破解版',
            desc: '直接给出 gitee.com/wit-ui 仓库地址并称"破解好了"，同时在掘金以"免费开源"名义发布并导流至 wit-ui（长图，点击查看完整内容）',
            src: require('@/assets/evidence/thumb/9.jpg'),
            full: require('@/assets/evidence/9.jpg'),
          },
          {
            id: 10,
            tall: true,
            title: '图 10 · 我方在群内的交涉与劝阻',
            desc: '2024-09-27，我们在对方所建的 wit-ui 群内明确劝阻：两三年间每个问题都无偿解答、还远程帮忙修复 electron 打包，对方"一早自己破解了自己用"我们并未追究，但建群分享付费版破解"真的影响到我们了"',
            src: require('@/assets/evidence/thumb/10.jpg'),
            full: require('@/assets/evidence/10.jpg'),
          },
          {
            id: 11,
            title: '图 11 · 侵权告知书（多次告诫无效）',
            desc: '同日向湖南三某信息技术有限公司多个邮箱送达《vab 系列软件侵权告知书》：载明该公司员工修改付费框架样式类名后以公司名义二次打包销售，附侵权网址与联系电话，要求立即下架，否则委托律师事务所追究法律责任——未获回应',
            src: require('@/assets/evidence/11.png'),
          },
          {
            id: 12,
            tall: true,
            title: '图 12 · 购买协议中的授权与禁止条款',
            desc: '协议明确：可开发商业项目、不限域名与项目数量，但不得将源码或代码片段分享第三方、不得二次销售、不得二次转售或倒卖、不得开源，尤其不得"对授权的产品进行简单包装后声称为自己的产品"，否则收回授权并追究法律责任（长图，点击查看完整内容）',
            src: require('@/assets/evidence/thumb/12.jpg'),
            full: require('@/assets/evidence/12.jpg'),
          },
          {
            id: 13,
            tall: true,
            title: '图 13 · 长期答疑与 799 元购买记录',
            desc: '2022—2023 年间持续向我们的开发人员免费提问；期间以 799 元购买 PRO 版，并要求发票开给"恒昌（上海）信息技术有限公司"（长图，点击查看完整内容）',
            src: require('@/assets/evidence/thumb/13.jpg'),
            full: require('@/assets/evidence/13.jpg'),
          },
          {
            id: 14,
            title: '图 14 · wit-ui 声明（2026-12-08 节选）',
            desc: '将我方指控定性为"造谣"，称已完成证据保全、保留追究法律责任的权利，全文未回应代码来源',
            src: require('@/assets/evidence/14.png'),
          },
          {
            id: 15,
            tall: true,
            title: '图 15 · 我方公开发布的长文（2026-10-05）',
            desc: '完整叙述事件经过，附正版与盗版系统 9 图对比（长图，点击查看完整内容）',
            src: require('@/assets/evidence/thumb/15.jpg'),
            full: require('@/assets/evidence/15.jpg'),
          },
        ],
        legalList: [
          {
            type: '民事赔偿',
            act: '未经许可故意避开或者破坏技术措施，公开破解方法与可用授权接口',
            basis:
              '《著作权法》第 53 条第（六）项、第 54 条；《反不正当竞争法》关于商业秘密与网络不正当竞争的规定；《民法典》第 1165 条、第 1169 条',
            result:
              '停止侵害、删除教程与接口页面、消除影响、赔礼道歉；赔偿按权利人实际损失或侵权获利计算，故意且情节严重的可判 1—5 倍惩罚性赔偿，法定赔偿上限 500 万元；提供破解工具与方法的，与直接实施者承担连带责任',
          },
          {
            type: '行政处罚',
            act: '公开传播破解教程、提供绕过授权的接口与工具',
            basis: '《著作权法》第 53 条；《计算机软件保护条例》第 24 条',
            result:
              '责令停止侵权、予以警告；没收违法所得，没收并销毁侵权复制品及主要用于制作侵权复制品的材料、工具、设备；违法经营额 5 万元以上的，可并处 1—5 倍罚款；无经营额或难以计算的，可并处 25 万元以下罚款',
          },
          {
            type: '刑事追责',
            act: '以营利为目的复制发行并破坏技术措施；披露授权接口、密钥等商业秘密；提供破解程序与工具',
            basis: '《刑法》第 217 条（侵犯著作权罪）、第 219 条（侵犯商业秘密罪）、第 285 条第 2 款与第 3 款、第 286 条',
            result:
              '侵犯著作权罪、侵犯商业秘密罪：情节严重处 3 年以下有期徒刑或拘役并处罚金，情节特别严重处 3—10 年并处罚金；提供侵入、非法控制计算机信息系统程序、工具罪：情节严重处 3 年以下——该罪不以营利为目的为前提',
          },
          {
            type: '采购使用方',
            act: '明知是侵权复制品仍采购、部署、使用',
            basis: '《计算机软件保护条例》第 30 条；《著作权法》第 53 条',
            result:
              '不知道且无合理理由知道的，不承担赔偿责任，但应当停止使用并销毁该复制品；明知或应知仍使用的，承担停止使用、销毁复制品并赔偿损失的责任。公立机构还将同时面临采购合规与审计层面的追责',
          },
        ],
        legalNotes: [
          `${highlight(
            '“免费公开”不是免责理由。'
          )}《刑法》第 285 条第 2 款、第 3 款并不以营利为目的作为前提，公开破解教程、提供破解工具本身即可入罪；以“开源”“技术分享”的名义发布，只影响量刑情节，不改变行为的违法性。`,
          `${highlight(
            '“只写教程、只给链接”同样要担责。'
          )}提供破解步骤、绕过授权的具体方法、可直接使用的接口地址，属于帮助侵权，可判令与直接实施者承担连带责任。`,
          `${highlight(
            '公开授权接口的后果比售卖破解版更重。'
          )}售卖是复制发行，公开接口是向不特定公众永久开放鉴权后门；若接口签名规则、密钥、白名单机制构成商业秘密，公开行为本身即构成披露，无需证明对方获利。`,
          `${highlight(
            '删除不等于免责。'
          )}侵权行为在公开的那一刻即已完成，事后删除只影响赔偿数额的认定，不影响责任成立；网页快照、搜索引擎缓存、第三方转载与访问日志，均可作为持续侵权的证据。`,
        ],
        legalFooter:
          '上述教程页面、接口文档与访问记录，我方在发现当日已通过网页快照、时间戳与第三方存证方式固定。是否追究、追究到哪一步，取决于对方接下来的选择。',
        timelineList: [
          {
            timestamp: '2018 年前后',
            title: '产品对外授权',
            desc: '前端框架对外售价 799–1399 元，涉事方从未购买过任何授权。',
          },
          {
            timestamp: '2025-12-23',
            title: '中山一院项目中标',
            desc: '中国政府采购网公示：湖南三某信息技术有限公司以 140 万元中标中山大学附属第一医院智慧药学服务平台项目。',
          },
          {
            timestamp: '2026-10-05',
            title: '完成系统比对取证',
            desc: '对盗版系统与正版系统逐模块比对并截图留证，盗版系统登录身份显示为"三某管理员"。',
          },
          {
            timestamp: '2026',
            title: '涉事方在群内公开破解与传播',
            desc: '当事人直接给出 gitee.com/wit-ui 仓库并称"破解好了"；讨论中称"注释掉这个插件就可以打包了""它的防盗确实简单了点"，破解点"大大小小 10 几个地方"；同期在掘金以"免费开源"名义发布并导流至 wit-ui。',
          },
          {
            timestamp: '2026-12-08',
            title: '涉事方发布声明',
            desc: 'wit-ui 发布声明，将我方指控定性为"造谣"，称已完成证据保全并保留追究法律责任的权利，全文未回应代码来源；同期未经我方同意，在自有网站公开破解教程与授权接口。',
          },
          {
            timestamp: '至今',
            title: '交涉无果',
            desc: '涉事企业知情但拒不承认，删除演示地址与相关服务；仅爱尔眼科作出回复。',
          },
        ],
      }
    },
  }
</script>

<style lang="scss" scoped>
  .piracy-evidence-container {
    &.is-standalone {
      min-height: 100vh;
      padding: 20px;
      background-color: #f5f7fa;

      /* 对外公开页没有侧边栏，宽屏下限制内容宽度并居中，避免卡片被拉伸 */
      > * {
        max-width: 1200px;
        margin-right: auto;
        margin-left: auto;
      }
    }

    .stat-grid {
      display: grid;
      grid-template-columns: repeat(4, minmax(0, 1fr));
      gap: 20px;
      margin-bottom: 20px;

      @media (max-width: 1199px) {
        grid-template-columns: repeat(2, minmax(0, 1fr));
      }

      @media (max-width: 575px) {
        grid-template-columns: minmax(0, 1fr);
      }
    }

    .stat-card {
      .stat-inner {
        display: flex;
        align-items: center;
      }

      .stat-icon {
        display: flex;
        align-items: center;
        justify-content: center;
        width: 48px;
        height: 48px;
        margin-right: 16px;
        font-size: 20px;
        color: #fff;
        border-radius: 10px;
      }

      .stat-value {
        font-size: 22px;
        font-weight: 700;
        line-height: 1.2;
        color: #303133;
      }

      .stat-label {
        margin-top: 4px;
        font-size: 13px;
        color: #909399;
      }
    }

    .detail-card {
      margin-bottom: 20px;
      overflow: hidden;
    }

    .key-alert {
      margin-bottom: 20px;

      ::v-deep .el-alert__title {
        line-height: 1.6;
      }
    }

    ::v-deep .el-descriptions-item__label {
      white-space: nowrap;
    }

    .card-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .card-title {
      font-size: 15px;
      font-weight: 600;
      color: #303133;
    }

    .card-subtitle {
      font-size: 12px;
      color: #909399;
    }

    .article-body {
      max-width: 980px;
    }

    .article-title {
      margin: 0 0 20px;
      font-size: 20px;
      font-weight: 700;
      line-height: 1.4;
      color: #303133;
    }

    .article-paragraph {
      margin: 0 0 16px;
      font-size: 14px;
      line-height: 1.9;
      color: #303133;
      text-align: justify;
    }

    .evidence-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(min(280px, 100%), 1fr));
      gap: 20px;
      align-items: start;
    }

    .evidence-item {
      display: flex;
      flex-direction: column;
    }

    .evidence-thumb {
      position: relative;
      /* 所有缩略图统一高度，标题与说明在每一行都能对齐，不再出现高低错位 */
      height: 260px;
      overflow: hidden;
      cursor: zoom-in;
      background-color: #f5f7fa;
      border: 1px solid #ebeef5;
      border-radius: 6px;

      ::v-deep .el-image {
        display: block;
        width: 100%;
        height: 100%;
      }

      ::v-deep .el-image__inner {
        display: block;
        width: 100%;
        height: 100%;
      }

      &.is-tall {
        ::v-deep .el-image__inner {
          object-position: top center;
        }
      }
    }

    .evidence-image {
      display: block;
      width: 100%;
      height: 100%;
    }

    .evidence-title {
      margin-bottom: 8px;
      font-size: 14px;
      font-weight: 600;
      line-height: 20px;
      color: #303133;
    }

    @media (min-width: 992px) {
      .evidence-title {
        display: flex;
        align-items: flex-end;
        min-height: 40px;
      }
    }

    .evidence-desc {
      margin-top: 8px;
      font-size: 12px;
      line-height: 1.6;
      color: #909399;
    }

    .legal-card {
      ::v-deep .el-card__body {
        display: flex;
        flex-direction: column;
        gap: 16px;
      }
    }

    .legal-lead {
      font-size: 14px;
      line-height: 1.9;
      color: #303133;
      text-align: justify;
    }

    .legal-strong {
      font-weight: 700;
      color: #d32f2f;
    }

    .legal-list {
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .legal-row {
      display: flex;
      align-items: flex-start;
      gap: 14px;
      padding: 14px 16px;
      background-color: #fafbfc;
      border: 1px solid #ebeef5;
      border-radius: 5px;

      @media (max-width: 767px) {
        flex-direction: column;
        gap: 8px;
      }
    }

    .legal-type {
      flex: none;
      width: 84px;
      padding: 2px 0;
      font-size: 13px;
      font-weight: 600;
      line-height: 20px;
      color: #d32f2f;
      text-align: center;
      background-color: #fdecea;
      border-radius: 5px;
    }

    .legal-content {
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .legal-act {
      font-size: 13px;
      font-weight: 600;
      line-height: 1.7;
      color: #303133;
    }

    .legal-basis {
      font-size: 12px;
      line-height: 1.6;
      color: #909399;
    }

    .legal-result {
      font-size: 13px;
      line-height: 1.8;
      color: #606266;
      text-align: justify;
    }

    .legal-notes {
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .legal-note {
      display: flex;
      align-items: flex-start;
      gap: 10px;
      padding: 12px 14px;
      background-color: #fef6f6;
      border-left: 3px solid #d32f2f;
      border-radius: 5px;
    }

    .legal-note-index {
      display: flex;
      flex: none;
      align-items: center;
      justify-content: center;
      width: 20px;
      height: 20px;
      font-size: 12px;
      font-weight: 600;
      color: #fff;
      background-color: #d32f2f;
      border-radius: 5px;
    }

    .legal-note-text {
      font-size: 13px;
      line-height: 1.8;
      color: #303133;
      text-align: justify;
    }

    .legal-footer {
      font-size: 13px;
      font-weight: 600;
      line-height: 1.8;
      color: #d32f2f;
    }

    .timeline-title {
      font-size: 14px;
      font-weight: 600;
      color: #303133;
    }

    .timeline-desc {
      margin-top: 4px;
      font-size: 13px;
      line-height: 1.6;
      color: #606266;
    }
  }
</style>
