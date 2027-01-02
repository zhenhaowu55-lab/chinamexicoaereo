[Uploading index.html…]()
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>AIRLINK · 价格数据库与自动报价引擎 V1.5</title>
<style>
:root{--navy:#142b45;--blue:#2563eb;--bg:#f4f6fa;--line:#e2e8f0;--muted:#64748b;--green:#15803d;--amber:#b45309;--red:#b91c1c}
*{box-sizing:border-box}body{margin:0;background:var(--bg);font:14px/1.5 Arial,"Microsoft YaHei",sans-serif;color:#172033}
header{background:var(--navy);color:white;padding:17px 24px;display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap}
.brand{font-size:18px;font-weight:800}.brand small{display:block;color:#cbd5e1;font-size:11px;font-weight:400}
.shell{display:flex;min-height:calc(100vh - 66px)}nav{width:225px;background:white;border-right:1px solid var(--line);padding:16px 12px}
nav button{display:block;width:100%;text-align:left;padding:11px;border:0;background:white;border-radius:8px;margin:3px 0;color:#334155;cursor:pointer}nav button.active{background:#eaf1ff;color:#1d4ed8;font-weight:700}
main{padding:23px;flex:1;max-width:1550px;min-width:0}h1{font-size:24px;margin:0 0 4px}h2{font-size:17px;margin:0 0 12px}h3{font-size:14px;margin:0 0 9px}
.sub{color:var(--muted);margin-bottom:19px}.panel,.metric{background:white;border:1px solid var(--line);border-radius:12px;padding:16px;margin-bottom:15px}
.grid{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:12px;margin-bottom:15px}.metric label{color:var(--muted);font-size:12px}.metric strong{display:block;font-size:23px;margin-top:5px}
.row{display:flex;gap:11px;flex-wrap:wrap;align-items:end}.field{display:flex;flex-direction:column;gap:5px;flex:1;min-width:145px;margin-bottom:10px}
label{font-size:12px;font-weight:650;color:#475569}input,select,textarea{width:100%;padding:9px;border:1px solid #cbd5e1;border-radius:7px;background:white;font:inherit;color:#172033}textarea{min-height:70px}
button.primary{background:var(--blue);color:white;border:0;border-radius:8px;padding:10px 15px;font-weight:700;cursor:pointer}button.secondary{background:white;border:1px solid #cbd5e1;color:#334155;border-radius:8px;padding:9px 13px;cursor:pointer}button.danger{background:#fee2e2;color:#991b1b;border:0;border-radius:7px;padding:7px 10px;cursor:pointer}
button:disabled{opacity:.45;cursor:not-allowed}
table{width:100%;border-collapse:collapse;font-size:13px}th,td{padding:9px;border-bottom:1px solid var(--line);text-align:left;white-space:nowrap}th{background:#f8fafc;color:var(--muted)}
.tablewrap{overflow:auto}.tag{display:inline-block;border-radius:20px;padding:3px 8px;font-size:11px;background:#e2e8f0}.green{background:#dcfce7;color:#166534}.amber{background:#fef3c7;color:#92400e}.red{background:#fee2e2;color:#991b1b}.blue{background:#dbeafe;color:#1e40af}
.notice{padding:11px 13px;border-radius:8px;background:#eff6ff;color:#1e40af;margin:10px 0;font-size:12px}.warn{background:#fff7ed;color:#9a3412}.success{background:#f0fdf4;color:#166534}
.actions{display:flex;gap:8px;flex-wrap:wrap;margin-top:12px}.hidden{display:none!important}.small{font-size:11px;color:var(--muted)}.muted{color:var(--muted)}.right{text-align:right}
.kpi{font-size:24px;font-weight:800;color:#166534}.sectionline{border:0;border-top:1px solid var(--line);margin:13px 0}
@media(max-width:900px){.shell{display:block}nav{width:100%;display:flex;overflow:auto;padding:8px}nav button{white-space:nowrap;width:auto}.grid{grid-template-columns:repeat(2,1fr)}main{padding:14px}}

/* V1.5.1 login and trial portal */
.login-screen{position:fixed;inset:0;z-index:9999;background:linear-gradient(135deg,#0b1d32 0%,#173b60 58%,#245d85 100%);display:flex;align-items:center;justify-content:center;padding:24px;overflow:auto}
.login-wrap{width:min(1040px,100%);display:grid;grid-template-columns:1.05fr .95fr;background:#fff;border-radius:22px;overflow:hidden;box-shadow:0 28px 80px #02081766;min-height:590px}
.login-brand{padding:52px 46px;color:#fff;background:linear-gradient(155deg,#102a45,#1c5278);display:flex;flex-direction:column;justify-content:space-between;position:relative}
.login-brand:after{content:"";position:absolute;width:360px;height:360px;border:1px solid #ffffff20;border-radius:50%;right:-160px;bottom:-180px;box-shadow:0 0 0 35px #ffffff08,0 0 0 75px #ffffff06}
.login-logo{font-size:21px;font-weight:800;letter-spacing:.5px}.login-logo span{display:block;font-size:11px;font-weight:400;color:#c4d7e8;letter-spacing:2px;margin-top:5px}
.login-brand h1{font-size:34px;line-height:1.2;margin:0 0 16px;max-width:460px}.login-brand p{color:#d3e1ee;max-width:420px;line-height:1.8}
.login-points{display:grid;gap:13px;margin-top:28px}.login-point{display:flex;gap:12px;align-items:center;color:#e5eff8;font-size:13px}.login-point b{width:28px;height:28px;border-radius:9px;background:#ffffff18;display:grid;place-items:center}
.login-panel{padding:48px 48px 36px;display:flex;flex-direction:column;justify-content:center}
.login-panel h2{font-size:25px;margin:0 0 5px;color:#142b45}.login-sub{color:#64748b;margin-bottom:28px;font-size:13px}
.login-field{margin:15px 0}.login-field label{display:block;font-weight:700;font-size:12px;margin-bottom:7px;color:#334155}.login-field input{width:100%;padding:13px 14px;border:1px solid #d7e0ea;border-radius:10px;font-size:14px;outline:none}.login-field input:focus{border-color:#2563eb;box-shadow:0 0 0 3px #2563eb18}
.login-submit{width:100%;border:0;border-radius:10px;padding:14px;background:#1d4f7a;color:#fff;font-size:14px;font-weight:700;cursor:pointer;margin-top:10px}.login-submit:hover{background:#153d61}
.login-error{color:#b91c1c;background:#fef2f2;padding:9px 11px;border-radius:8px;font-size:12px;margin-top:10px;display:none}
.demo-box{margin-top:20px;background:#f5f8fc;border:1px solid #e3eaf2;border-radius:11px;padding:12px 14px}.demo-box summary{font-size:12px;font-weight:700;color:#334155;cursor:pointer}.demo-accounts{font-size:11px;color:#64748b;line-height:1.7;margin-top:9px}.demo-accounts code{background:#e8eef6;padding:2px 5px;border-radius:4px;color:#1e3a5f}
.login-foot{font-size:10px;color:#94a3b8;text-align:center;margin-top:22px;line-height:1.6}
#clientPortal{display:none;min-height:100vh;background:#f4f6fa}
.portal-header{background:#142b45;color:#fff;padding:18px 26px;display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap}
.portal-shell{max-width:1120px;margin:30px auto;padding:0 20px}
.portal-welcome{margin-bottom:22px}.portal-welcome h1{margin:0 0 5px;color:#142b45}.portal-welcome p{margin:0;color:#64748b}
.portal-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:15px;margin:20px 0}
.portal-card{background:white;border:1px solid #e2e8f0;border-radius:13px;padding:18px}
.portal-card label{font-size:12px;color:#64748b}.portal-card strong{display:block;font-size:24px;margin-top:8px;color:#142b45}
.portal-table{background:white;border:1px solid #e2e8f0;border-radius:13px;padding:18px;overflow:auto}
.logout-btn{border:1px solid #ffffff66;background:#ffffff12;color:white;border-radius:8px;padding:8px 12px;cursor:pointer}
.upload-grid{display:grid;grid-template-columns:1fr 1fr;gap:14px}.upload-box{border:1px dashed #94a3b8;border-radius:10px;padding:14px;background:#f8fafc}.upload-box input{margin-top:8px}.doc-row{display:flex;justify-content:space-between;gap:10px;align-items:center;padding:9px 0;border-bottom:1px solid #e2e8f0}.doc-meta{font-size:11px;color:#64748b}.doc-actions{display:flex;gap:8px;align-items:center}@media(max-width:760px){.upload-grid{grid-template-columns:1fr}}
.top-logout{border:1px solid #ffffff55;background:#ffffff15;color:#fff;border-radius:8px;padding:7px 11px;cursor:pointer}
@media(max-width:760px){.login-wrap{grid-template-columns:1fr}.login-brand{padding:30px;min-height:260px}.login-brand h1{font-size:26px}.login-panel{padding:30px 24px}.login-points{display:none}.portal-grid{grid-template-columns:1fr}}

</style></head>
<body>

<div id="loginScreen" class="login-screen">
  <div class="login-wrap">
    <section class="login-brand">
      <div class="login-logo">✈ AIRLINK LOGISTICS <span>CHINA → MEXICO · INTERNATIONAL CARGO</span></div>
      <div>
        <div class="tag" style="background:#ffffff20;color:#e6f2ff;margin-bottom:18px">LOGISTICS MANAGEMENT PLATFORM</div>
        <h1>连接中国与墨西哥<br>让物流更简单</h1>
        <p>空运价格管理、自动报价与客户服务门户。请使用分配给您的试用账号登录。</p>
        <div class="login-points">
          <div class="login-point"><b>✓</b> 空运价格与报价管理</div>
          <div class="login-point"><b>✓</b> 中墨跨境物流服务协同</div>
          <div class="login-point"><b>✓</b> 员工与客户分角色体验</div>
        </div>
      </div>
      <div style="font-size:11px;color:#b8ccdd">AIRLINK LOGISTICS · V1.5.1 TRIAL</div>
    </section>
    <section class="login-panel">
      <h2>欢迎登录</h2>
      <div class="login-sub">Welcome back · 登录您的工作空间</div>
      <form id="trialLoginForm">
        <div class="login-field"><label for="loginUser">账号 / Username</label><input id="loginUser" autocomplete="username" placeholder="请输入试用账号" required></div>
        <div class="login-field"><label for="loginPass">密码 / Password</label><input id="loginPass" type="password" autocomplete="current-password" placeholder="请输入密码" required></div>
        <button class="login-submit" type="submit">登录系统 / Sign in　→</button>
        <div id="loginError" class="login-error">账号或密码不正确，请检查后重试。</div>
      </form>
      <details class="demo-box" open>
        <summary>试用账号（点击可查看）</summary>
        <div class="demo-accounts">
          超级管理员：<code>admin</code> / <code>Airlink2026!</code><br>
          价格管理员：<code>pricing</code> / <code>Airlink2026!</code><br>
          审核经理：<code>review</code> / <code>Airlink2026!</code><br>
          销售人员：<code>sales</code> / <code>Airlink2026!</code><br>
          客户门户：<code>client</code> / <code>Airlink2026!</code>
        </div>
      </details>
      <div class="login-foot">试用版本 · 请勿输入真实客户资料、付款信息或商业机密。<br>Demo accounts are local only and are not secure production credentials.</div>
    </section>
  </div>
</div>

<div id="clientPortal">
  <div class="portal-header">
    <div><strong>✈ AIRLINK LOGISTICS</strong><div style="font-size:10px;color:#cbd5e1">CUSTOMER PORTAL · CHINA → MEXICO</div></div>
    <div style="display:flex;align-items:center;gap:12px"><span id="clientUserLabel" style="font-size:12px">客户试用账号</span><button class="logout-btn" onclick="logoutTrial()">退出登录</button></div>
  </div>
  <div class="portal-shell">
    <div class="portal-welcome"><h1>客户服务中心</h1><p>欢迎使用 AIRLINK 客户门户。这里是客户侧功能体验界面。</p></div>
    <div class="notice">当前为客户门户演示页面。订单、报价、付款状态均为示意数据，不代表真实业务记录。</div>
    <div class="portal-grid">
      <div class="portal-card"><label>待确认报价</label><strong>2</strong><span class="small">需要您确认的报价（演示）</span></div>
      <div class="portal-card"><label>运输中订单</label><strong>3</strong><span class="small">中国 → 墨西哥（演示）</span></div>
      <div class="portal-card"><label>待付款金额</label><strong>—</strong><span class="small">正式版接入财务核实后显示</span></div>
    </div>
    <div class="portal-table">
      <h2 style="margin-top:0">我的近期订单 / My Recent Shipments</h2>
      <table style="width:100%;border-collapse:collapse">
        <thead><tr><th>订单编号</th><th>服务</th><th>起运地</th><th>目的地</th><th>状态</th></tr></thead>
        <tbody>
          <tr><td>AL-MX-26001</td><td>空运 + 清关</td><td>CAN</td><td>MEX</td><td><span class="tag blue">运输中（演示）</span></td></tr>
          <tr><td>AL-MX-26002</td><td>空运 + 派送</td><td>SZX</td><td>NLU</td><td><span class="tag amber">待付款核实（演示）</span></td></tr>
          <tr><td>AL-MX-26003</td><td>空运</td><td>HKG</td><td>GDL</td><td><span class="tag green">已完成（演示）</span></td></tr>
        </tbody>
      </table>
      <p class="small" style="margin-bottom:0">选择订单后，可在下方上传该订单的商业发票和装箱单。</p>
    </div>
    <div class="portal-table" style="margin-top:16px">
      <h2 style="margin-top:0">订单资料上传 / Order Documents</h2>
      <div class="notice warn">当前为界面演示：文件只在本浏览器临时读取，不会传到服务器，也不会让员工在其他设备看到。请勿上传真实商业文件。</div>
      <div class="field" style="max-width:420px;margin:12px 0">
        <label for="docOrder">选择订单 / Select Order</label>
        <select id="docOrder" onchange="renderOrderDocs()">
          <option value="AL-MX-26001">AL-MX-26001 · CAN → MEX</option>
          <option value="AL-MX-26002">AL-MX-26002 · SZX → NLU</option>
          <option value="AL-MX-26003">AL-MX-26003 · HKG → GDL</option>
        </select>
      </div>
      <div class="upload-grid">
        <div class="upload-box"><b>商业发票 / Commercial Invoice</b><div class="doc-meta">PDF、XLS、XLSX、JPG、PNG</div><input type="file" id="invoiceFiles" accept=".pdf,.xls,.xlsx,.jpg,.jpeg,.png" multiple><button class="primary" style="margin-top:9px" onclick="addOrderDocs('invoice')">添加发票文件</button></div>
        <div class="upload-box"><b>装箱单 / Packing List</b><div class="doc-meta">PDF、XLS、XLSX、JPG、PNG</div><input type="file" id="packingFiles" accept=".pdf,.xls,.xlsx,.jpg,.jpeg,.png" multiple><button class="primary" style="margin-top:9px" onclick="addOrderDocs('packing')">添加装箱单</button></div>
      </div>
      <h3 style="margin:20px 0 6px">本订单已选择的文件</h3><div id="orderDocsList"><span class="small">尚未选择文件。</span></div>
    </div>
  </div>
</div>

<header><div class="brand">✈ AIRLINK LOGISTICS <small>CHINA → MEXICO · PRICING DATABASE & SALES QUOTE ENGINE</small></div><div><span class="tag blue">V1.5.1 TRIAL</span>　<span id="roleText">未登录</span>　<button class="top-logout" onclick="logoutTrial()">退出登录</button></div></header>
<div class="shell">
<nav>
<button class="active" data-page="dashboard">▦　价格总览</button>
<button data-page="batch">＋　价格批次管理</button>
<button data-page="database">▤　采购价格数据库</button>
<button data-page="quote">▣　自动销售报价</button>
<button data-page="history">◷　审批与历史版本</button>
<button data-page="settings">⚙　规则与权限</button>
</nav>
<main>
<section id="dashboard" class="page">
<h1>价格管理总览</h1><div class="sub">自定义重量区间 · 手动有效期 · 毛利率定价 · 双人审批</div>
<div class="grid">
<div class="metric"><label>已发布价格批次</label><strong id="publishedNum">1</strong></div>
<div class="metric"><label>采购价格规则</label><strong id="rulesNum">6</strong></div>
<div class="metric"><label>待审核批次</label><strong id="reviewNum">0</strong></div>
<div class="metric"><label>已生成报价</label><strong id="quotesNum">0</strong></div>
</div>
<div class="notice">所有金额以 RMB 作为默认报价币种。采购成本仅授权角色可见。新批次发布不覆盖旧报价；历史报价使用创建时的价格快照。</div>
<div class="panel"><h2>当前已发布批次</h2><div class="tablewrap"><table><thead><tr><th>批次编号</th><th>有效期</th><th>采购规则数</th><th>审核人</th><th>状态</th></tr></thead><tbody id="dashboardBatches"></tbody></table></div></div>
<div class="panel"><h2>货物类别与报价限制</h2><table><thead><tr><th>类别</th><th>价格设置</th><th>报价前置条件</th></tr></thead><tbody>
<tr><td>普货 / General Cargo</td><td>独立重量段</td><td>货物信息审核</td></tr>
<tr><td>带电 / Battery Goods</td><td>独立重量段</td><td>电池类型、UN38.3及航空承运条件等按货物情况审核</td></tr>
<tr><td>手机 / Mobile Phones</td><td>独立重量段</td><td>电池、品牌真实性及墨西哥进口要求审核</td></tr>
<tr><td>仿冒/未经授权品牌货物</td><td>不建立可执行报价</td><td><span class="tag red">禁止报价及承运</span></td></tr>
</tbody></table></div>
</section>
<section id="batch" class="page hidden">
<h1>价格批次管理</h1><div class="sub">手动设置每个批次的生效与截止日期；提交后由另一名管理员审核</div>
<div class="panel"><h2>创建新批次</h2><div class="row">
<div class="field"><label>批次编号</label><input id="newBatchId" readonly></div>
<div class="field"><label>生效日期 *</label><input id="validFrom" type="date"></div>
<div class="field"><label>截止日期 *</label><input id="validTo" type="date"></div>
<div class="field"><label>创建管理员</label><select id="creator"><option value="Admin A">价格管理员 A</option><option value="Admin B">价格管理员 B</option></select></div>
<div class="field"><label>采购币种</label><select id="batchCurrency"><option>RMB</option><option>USD</option><option>MXN</option></select></div>
</div><button class="primary" onclick="createBatch()">创建草稿批次</button> <span id="batchStatusMsg" class="small"></span></div>
<div class="panel"><h2>向当前草稿批次添加采购价格</h2><div class="row">
<div class="field"><label>货物类别</label><select id="category"><option value="general">普货</option><option value="battery">带电货物</option><option value="phone">手机</option></select></div>
<div class="field"><label>起运机场</label><select id="origin"><option>CAN</option><option>SZX</option><option>PVG</option><option>HKG</option><option>PEK</option></select></div>
<div class="field"><label>目的机场</label><select id="destination"><option>MEX</option><option>NLU</option><option>GDL</option><option>MTY</option></select></div>
<div class="field"><label>供应商</label><input id="supplier" placeholder="供应商/航空代理名称"></div>
<div class="field"><label>重量下限 KG</label><input id="minKg" type="number" step=".01" value="45"></div>
<div class="field"><label>重量上限 KG（不含）</label><input id="maxKg" type="number" step=".01" value="100"></div>
<div class="field"><label>采购单价 RMB/KG</label><input id="buyRate" type="number" step=".01" placeholder="例如 38.50"></div>
<div class="field"><label>最低收费 RMB/票</label><input id="minCharge" type="number" step=".01" value="0"></div>
</div><div class="small">重量区间采用 [下限, 上限) 规则，例如 45–100 KG 表示重量 ≥45 且 &lt;100。不同类别可独立设置区间。</div>
<div class="actions"><button class="primary" onclick="addRule()">添加采购价格</button><button class="secondary" onclick="loadExampleTiers()">载入演示区间（本类别）</button></div>
<div class="tablewrap" style="margin-top:14px"><table><thead><tr><th>类别</th><th>航线</th><th>供应商</th><th>重量区间</th><th>采购单价</th><th>最低收费</th><th>操作</th></tr></thead><tbody id="draftRuleRows"></tbody></table></div>
<div class="actions"><button class="secondary" onclick="submitForReview()">提交双人审核</button></div>
<div class="notice warn">提交后草稿锁定。另一名管理员必须登录/选择自己的账号进行审核；创建人不能审核自己的批次。演示版以角色选择模拟身份，正式系统必须由服务端认证用户身份。</div>
</div>
</section>
<section id="database" class="page hidden">
<h1>采购价格数据库</h1><div class="sub">只展示已发布采购价格规则；管理员可按批次、类别、航线查询</div>
<div class="panel"><div class="row">
<div class="field"><label>批次</label><select id="filterBatch" onchange="renderDatabase()"><option value="">全部已发布批次</option></select></div>
<div class="field"><label>货物类别</label><select id="filterCat" onchange="renderDatabase()"><option value="">全部类别</option><option value="general">普货</option><option value="battery">带电货物</option><option value="phone">手机</option></select></div>
<div class="field"><label>起运机场</label><select id="filterOrigin" onchange="renderDatabase()"><option value="">全部</option><option>CAN</option><option>SZX</option><option>PVG</option><option>HKG</option><option>PEK</option></select></div>
</div><div class="tablewrap"><table><thead><tr><th>批次</th><th>类别</th><th>航线</th><th>供应商</th><th>重量区间 KG</th><th>采购单价</th><th>最低收费</th><th>有效期</th></tr></thead><tbody id="databaseRows"></tbody></table></div></div>
</section>
<section id="quote" class="page hidden">
<h1>自动销售报价引擎</h1><div class="sub">按有效采购规则匹配成本，依据目标毛利率反算客户销售价</div>
<div class="panel"><h2>询价输入</h2><div class="row">
<div class="field"><label>货物类别</label><select id="qCat"><option value="general">普货</option><option value="battery">带电货物</option><option value="phone">手机</option></select></div>
<div class="field"><label>起运机场</label><select id="qOrigin"><option>CAN</option><option>SZX</option><option>PVG</option><option>HKG</option><option>PEK</option></select></div>
<div class="field"><label>目的机场</label><select id="qDest"><option>MEX</option><option>NLU</option><option>GDL</option><option>MTY</option></select></div>
<div class="field"><label>计费重量 KG</label><input id="qWeight" type="number" step=".01" value="80"></div>
<div class="field"><label>实际重量 KG</label><input id="qActual" type="number" step=".01" value="80"></div>
<div class="field"><label>长 CM</label><input id="qL" type="number" value="80"></div>
<div class="field"><label>宽 CM</label><input id="qW" type="number" value="60"></div>
<div class="field"><label>高 CM</label><input id="qH" type="number" value="50"></div>
<div class="field"><label>体积系数</label><select id="qDivisor"><option value="6000">6000（示例，按承运合同确认）</option><option value="5000">5000（按合同配置）</option></select></div>
<div class="field"><label>目标毛利率 %</label><input id="qMargin" type="number" step=".1" value="20"></div>
<div class="field"><label>货物合规状态</label><select id="qCompliance"><option value="pending">待审核</option><option value="approved">已审核通过</option><option value="counterfeit">确认假冒/未经授权品牌</option></select></div>
</div><h3>其他成本（RMB）</h3><div class="row">
<div class="field"><label>中国操作</label><input id="qOriginFee" type="number" value="250"></div>
<div class="field"><label>燃油/安检等附加费</label><input id="qSurcharge" type="number" value="300"></div>
<div class="field"><label>墨西哥操作</label><input id="qDestFee" type="number" value="350"></div>
<div class="field"><label>清关代理服务</label><input id="qCustoms" type="number" value="700"></div>
<div class="field"><label>末端派送</label><input id="qDelivery" type="number" value="850"></div>
<div class="field"><label>风险准备金</label><input id="qRisk" type="number" value="100"></div>
</div><div class="row"><div class="field"><label>进口税费</label><select id="qTax"><option value="excluded">另计，不含在物流报价</option><option value="deposit">单独列示客户税费预存款</option></select></div><div class="field"><label>销售报价币种</label><select id="qCurrency"><option>RMB</option><option>USD</option><option>MXN</option></select></div></div>
<button class="primary" onclick="calculateQuote()">匹配价格并计算销售报价</button><div id="quoteOutput" class="panel hidden" style="margin-top:14px"></div></div>
<div class="panel"><h2>历史报价快照</h2><div class="tablewrap"><table><thead><tr><th>报价编号</th><th>批次</th><th>类别/航线</th><th>计费重量</th><th>成本</th><th>销售报价</th><th>毛利率</th><th>状态</th></tr></thead><tbody id="quoteHistory"></tbody></table></div></div>
</section>
<section id="history" class="page hidden">
<h1>审批与历史版本</h1><div class="sub">双人审批、版本追溯及历史价格快照</div>
<div class="panel"><h2>当前演示身份</h2><div class="row"><div class="field"><label>切换演示管理员身份</label><select id="reviewerRole" onchange="updateRole()"><option value="Admin A">价格管理员 A</option><option value="Admin B">价格管理员 B</option></select></div></div><div class="notice warn">此处角色切换仅用于测试审批流程。正式环境需要账号密码、服务端角色权限和不可篡改审计日志。</div></div>
<div class="panel"><h2>批次审批列表</h2><div class="tablewrap"><table><thead><tr><th>批次</th><th>创建人</th><th>有效期</th><th>规则数</th><th>状态</th><th>审批人</th><th>审批操作</th></tr></thead><tbody id="approvalRows"></tbody></table></div></div>
<div class="panel"><h2>全部价格版本</h2><div class="tablewrap"><table><thead><tr><th>批次编号</th><th>状态</th><th>创建人</th><th>审批人</th><th>有效期</th><th>价格行数</th></tr></thead><tbody id="allBatchRows"></tbody></table></div></div>
</section>
<section id="settings" class="page hidden">
<h1>系统规则与权限</h1><div class="sub">V1.5 已确认的价格治理规则</div>
<div class="panel"><h2>定价规则</h2><table><tbody>
<tr><td>财务本位币</td><td><b>RMB</b></td></tr><tr><td>默认客户报价币种</td><td><b>RMB</b></td></tr><tr><td>重量区间</td><td><b>各货物类别自定义</b></td></tr><tr><td>价格更新</td><td><b>管理员手动设置有效期</b></td></tr><tr><td>销售价计算</td><td><b>成本 ÷ (1 - 目标毛利率)</b></td></tr><tr><td>审批</td><td><b>创建人与审核人必须不同</b></td></tr><tr><td>旧报价</td><td><b>保留报价时价格快照</b></td></tr></tbody></table></div>
<div class="panel"><h2>正式上线必须实现</h2><ul>
<li>服务端数据库（PostgreSQL）及备份、事务控制。</li><li>真实身份认证和RBAC权限；不能依靠前端角色下拉框保护采购价格。</li><li>价格批次审批、发布、撤回均保留审计日志。</li><li>防止同一类别/航线/供应商的重量区间重叠及重复价格规则。</li><li>客户销售报价与采购成本分权限展示。</li><li>外币报价必须使用已审批汇率，保存原币金额和汇率快照。</li><li>商品合规审核作为独立放行条件；不支持假冒或未经授权品牌货物。</li></ul></div>
</section>
</main></div>
<script>

const TRIAL_USERS = {
  admin:{password:"Airlink2026!",name:"超级管理员",role:"Admin A",kind:"staff"},
  pricing:{password:"Airlink2026!",name:"价格管理员",role:"Admin A",kind:"staff"},
  review:{password:"Airlink2026!",name:"审核经理",role:"Admin B",kind:"staff"},
  sales:{password:"Airlink2026!",name:"销售人员",role:"Sales",kind:"staff"},
  client:{password:"Airlink2026!",name:"客户试用账号",role:"Client",kind:"client"}
};
const demoOrderDocs={};
function addOrderDocs(kind){
  const order=document.getElementById("docOrder").value;
  const input=document.getElementById(kind==="invoice"?"invoiceFiles":"packingFiles");
  const files=Array.from(input.files||[]);
  if(!files.length){alert("请先选择文件。");return;}
  const allowed=["pdf","xls","xlsx","jpg","jpeg","png"];
  const bad=files.find(f=>!allowed.includes((f.name.split(".").pop()||"").toLowerCase()));
  if(bad){alert("文件格式不支持："+bad.name);return;}
  if(!demoOrderDocs[order])demoOrderDocs[order]=[];
  files.forEach(f=>demoOrderDocs[order].push({name:f.name,size:f.size,kind,added:new Date().toLocaleString()}));
  input.value="";renderOrderDocs();
  alert("已加入本次演示的文件列表。注意：文件尚未上传到服务器。");
}
function renderOrderDocs(){
  const order=document.getElementById("docOrder").value;
  const list=document.getElementById("orderDocsList");
  const docs=demoOrderDocs[order]||[];
  if(!docs.length){list.innerHTML='<span class="small">尚未选择文件。</span>';return;}
  list.innerHTML=docs.map((d,i)=>`<div class="doc-row"><div><b>${escapeHtml(d.name)}</b><div class="doc-meta">${d.kind==="invoice"?"商业发票":"装箱单"} · ${(d.size/1024).toFixed(1)} KB · ${escapeHtml(d.added)}</div></div><span class="tag amber">本地演示</span><button class="danger" onclick="removeOrderDoc('${order}',${i})">移除</button></div>`).join("");
}
function escapeHtml(v){return String(v).replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));}
function removeOrderDoc(order,index){demoOrderDocs[order].splice(index,1);renderOrderDocs();}

function applyTrialRole(username,user){
  const roleText=document.getElementById("roleText");
  roleText.textContent="已登录："+user.name+"（试用）";
  if(user.kind==="client"){
    document.querySelector(".shell").style.display="none";
    document.querySelector("body > header").style.display="none";
    document.getElementById("clientPortal").style.display="block";
    document.getElementById("clientUserLabel").textContent=user.name+" · "+username;
    return;
  }
  document.querySelector(".shell").style.display="";
  document.querySelector("body > header").style.display="flex";
  document.getElementById("clientPortal").style.display="none";
  currentRole=user.role;
  if(user.role==="Sales"){
    ["batch","database","history","settings"].forEach(id=>{
      const b=document.querySelector('nav button[data-page="'+id+'"]');
      if(b)b.style.display="none";
    });
    document.querySelector('nav button[data-page="dashboard"]').style.display="none";
    document.querySelector('nav button[data-page="quote"]').click();
  } else {
    document.querySelectorAll("nav button").forEach(b=>b.style.display="block");
    if(user.role==="Admin B"){
      document.querySelector('nav button[data-page="batch"]').style.display="none";
      document.querySelector('nav button[data-page="database"]').style.display="none";
      document.querySelector('nav button[data-page="settings"]').style.display="none";
    }
    if(user.role==="Admin A"){
      document.querySelector('nav button[data-page="history"]').style.display="block";
    }
    document.querySelector('nav button[data-page="dashboard"]').click();
  }
  const rr=document.getElementById("reviewerRole");
  if(rr && (user.role==="Admin A"||user.role==="Admin B")){
    rr.value=user.role;
    if(typeof updateRole==="function")updateRole();
  }
}
document.getElementById("trialLoginForm").addEventListener("submit",function(e){
  e.preventDefault();
  const username=document.getElementById("loginUser").value.trim().toLowerCase();
  const password=document.getElementById("loginPass").value;
  const user=TRIAL_USERS[username];
  if(!user || user.password!==password){
    document.getElementById("loginError").style.display="block";
    return;
  }
  document.getElementById("loginError").style.display="none";
  document.getElementById("loginScreen").style.display="none";
  applyTrialRole(username,user);
});
function logoutTrial(){
  document.getElementById("clientPortal").style.display="none";
  document.querySelector(".shell").style.display="none";
  document.querySelector("body > header").style.display="none";
  document.getElementById("loginScreen").style.display="flex";
  document.getElementById("loginPass").value="";
  document.getElementById("loginUser").value="";
}

const CAT={general:"普货",battery:"带电货物",phone:"手机"};
let batches=[{id:"AIR-RATE-2026-W52",from:"2026-12-21",to:"2026-12-31",creator:"Admin A",reviewer:"Admin B",status:"已发布",currency:"RMB",rules:[
{cat:"general",o:"CAN",d:"MEX",supplier:"供应商 A（演示）",min:45,max:100,rate:38.5,minCharge:0},
{cat:"general",o:"CAN",d:"MEX",supplier:"供应商 A（演示）",min:100,max:300,rate:35,minCharge:0},
{cat:"general",o:"SZX",d:"MEX",supplier:"供应商 B（演示）",min:50,max:150,rate:40,minCharge:0},
{cat:"battery",o:"CAN",d:"MEX",supplier:"电池货物代理（演示）",min:30,max:80,rate:49,minCharge:0},
{cat:"phone",o:"HKG",d:"MEX",supplier:"手机运输代理（演示）",min:20,max:100,rate:63,minCharge:0},
{cat:"phone",o:"CAN",d:"NLU",supplier:"手机运输代理 B（演示）",min:100,max:300,rate:59,minCharge:0}
]}];
let quotes=[];let draftId=null;let currentRole="Admin A";let seq=1;
const $=id=>document.getElementById(id);
const esc=s=>String(s??"").replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
const fmt=n=>"RMB "+Number(n||0).toLocaleString("en-US",{minimumFractionDigits:2,maximumFractionDigits:2});
const statusTag=s=>`<span class="tag ${s==="已发布"?"green":s==="待审核"?"amber":s==="已拒绝"?"red":"blue"}">${s}</span>`;
function makeId(){return "AIR-RATE-"+new Date().getFullYear()+"-"+String(batches.length+1).padStart(3,"0")}
function render(){
$("publishedNum").textContent=batches.filter(b=>b.status==="已发布").length;
$("rulesNum").textContent=batches.reduce((a,b)=>a+b.rules.length,0);
$("reviewNum").textContent=batches.filter(b=>b.status==="待审核").length;
$("quotesNum").textContent=quotes.length;
$("dashboardBatches").innerHTML=batches.filter(b=>b.status==="已发布").slice().reverse().map(b=>`<tr><td>${esc(b.id)}</td><td>${b.from} 至 ${b.to}</td><td>${b.rules.length}</td><td>${esc(b.reviewer||"—")}</td><td>${statusTag(b.status)}</td></tr>`).join("")||'<tr><td colspan="5">暂无已发布批次</td></tr>';
renderDraft();renderDatabase();renderApproval();renderQuotes();
}
function renderDraft(){
let b=batches.find(x=>x.id===draftId);
$("draftRuleRows").innerHTML=b&&b.rules.length?b.rules.map((r,i)=>`<tr><td>${CAT[r.cat]}</td><td>${r.o} → ${r.d}</td><td>${esc(r.supplier)}</td><td>${r.min}–${r.max} KG</td><td>${fmt(r.rate)}/KG</td><td>${fmt(r.minCharge)}</td><td><button class="danger" onclick="removeRule(${i})" ${b.status!=="草稿"?"disabled":""}>删除</button></td></tr>`).join(""):'<tr><td colspan="7" class="muted">当前批次暂无价格行</td></tr>';
}
function renderDatabase(){
let filterB=$("filterBatch").value,filterC=$("filterCat").value,filterO=$("filterOrigin").value;
let published=batches.filter(b=>b.status==="已发布");
$("filterBatch").innerHTML='<option value="">全部已发布批次</option>'+published.map(b=>`<option value="${esc(b.id)}">${esc(b.id)}</option>`).join("");
$("filterBatch").value=filterB;
let rows=[];published.forEach(b=>{if(filterB&&b.id!==filterB)return;b.rules.forEach(r=>{if(filterC&&r.cat!==filterC)return;if(filterO&&r.o!==filterO)return;rows.push({b,r})})});
$("databaseRows").innerHTML=rows.map(({b,r})=>`<tr><td>${esc(b.id)}</td><td>${CAT[r.cat]}</td><td>${r.o} → ${r.d}</td><td>${esc(r.supplier)}</td><td>[${r.min}, ${r.max})</td><td>${fmt(r.rate)}/KG</td><td>${fmt(r.minCharge)}</td><td>${b.from} 至 ${b.to}</td></tr>`).join("")||'<tr><td colspan="8" class="muted">没有符合条件的价格规则</td></tr>';
}
function renderApproval(){
$("approvalRows").innerHTML=batches.filter(b=>b.status==="待审核").map(b=>`<tr><td>${esc(b.id)}</td><td>${esc(b.creator)}</td><td>${b.from} 至 ${b.to}</td><td>${b.rules.length}</td><td>${statusTag(b.status)}</td><td>${esc(b.reviewer||"待审批")}</td><td>${b.creator===currentRole?'<span class="tag red">创建人不可自审</span>':`<button class="primary" onclick="approve('${esc(b.id)}')">批准发布</button> <button class="secondary" onclick="reject('${esc(b.id)}')">退回修改</button>`}</td></tr>`).join("")||'<tr><td colspan="7" class="muted">当前没有待审核批次</td></tr>';
$("allBatchRows").innerHTML=batches.slice().reverse().map(b=>`<tr><td>${esc(b.id)}</td><td>${statusTag(b.status)}</td><td>${esc(b.creator)}</td><td>${esc(b.reviewer||"—")}</td><td>${b.from} 至 ${b.to}</td><td>${b.rules.length}</td></tr>`).join("");
}
function renderQuotes(){
$("quoteHistory").innerHTML=quotes.slice().reverse().map(q=>`<tr><td>${q.id}</td><td>${esc(q.batch)}</td><td>${CAT[q.cat]} · ${q.o}→${q.d}</td><td>${q.kg.toFixed(2)} KG</td><td>${fmt(q.cost)}</td><td>${q.currency} ${q.sales.toFixed(2)}</td><td>${q.margin.toFixed(2)}%</td><td><span class="tag green">已生成快照</span></td></tr>`).join("")||'<tr><td colspan="8" class="muted">尚无报价记录</td></tr>';
}
function createBatch(){
let from=$("validFrom").value,to=$("validTo").value;if(!from||!to||to<from){alert("请设置正确的有效日期");return}
let id=$("newBatchId").value;if(batches.some(b=>b.id===id)){id=makeId()+"-"+Date.now().toString().slice(-3)}
let b={id,from,to,creator:$("creator").value,reviewer:null,status:"草稿",currency:$("batchCurrency").value,rules:[]};batches.push(b);draftId=id;$("batchStatusMsg").textContent="已创建："+id;render();
}
function overlap(a,b){return a.min<b.max&&b.min<a.max}
function addRule(){
let b=batches.find(x=>x.id===draftId);if(!b||b.status!=="草稿"){alert("请先创建或选择一个草稿批次");return}
let r={cat:$("category").value,o:$("origin").value,d:$("destination").value,supplier:$("supplier").value.trim(),min:+$("minKg").value,max:+$("maxKg").value,rate:+$("buyRate").value,minCharge:+$("minCharge").value};
if(!r.supplier||r.min<0||r.max<=r.min||r.rate<=0||r.minCharge<0){alert("请检查供应商、重量区间和价格");return}
let conflict=b.rules.find(x=>x.cat===r.cat&&x.o===r.o&&x.d===r.d&&x.supplier===r.supplier&&overlap(x,r));
if(conflict){alert("该类别、航线、供应商的重量区间与已有规则重叠，请调整区间。");return}
b.rules.push(r);renderDraft();
}
function removeRule(i){let b=batches.find(x=>x.id===draftId);if(b?.status==="草稿"){b.rules.splice(i,1);renderDraft()}}
function loadExampleTiers(){
let b=batches.find(x=>x.id===draftId);if(!b||b.status!=="草稿"){alert("请先创建草稿批次");return}
let cat=$("category").value,o=$("origin").value,d=$("destination").value,s=$("supplier").value.trim()||"演示供应商";
let tiers=cat==="general"?[[45,100,38],[100,300,35],[300,500,33]]:cat==="battery"?[[30,80,49],[80,200,46]]:[[20,100,63],[100,300,59]];
for(let [min,max,rate] of tiers){let r={cat,o,d,supplier:s,min,max,rate,minCharge:0};if(!b.rules.some(x=>x.cat===cat&&x.o===o&&x.d===d&&x.supplier===s&&overlap(x,r)))b.rules.push(r)}
renderDraft();
}
function submitForReview(){let b=batches.find(x=>x.id===draftId);if(!b||b.status!=="草稿"||!b.rules.length){alert("请先创建有价格规则的草稿批次");return}b.status="待审核";render();alert("已提交双人审核。请切换到另一名管理员身份审批。")}
function approve(id){let b=batches.find(x=>x.id===id);if(!b||b.status!=="待审核")return;if(b.creator===currentRole){alert("双人审批限制：创建人不能审批自己的批次。");return}if(!confirm("确认由 "+currentRole+" 审核并发布 "+id+"？"))return;b.reviewer=currentRole;b.status="已发布";render();alert("演示批次已发布。")}
function reject(id){let b=batches.find(x=>x.id===id);if(!b||b.creator===currentRole)return;b.status="已拒绝";b.reviewer=currentRole;render()}
function updateRole(){currentRole=$("reviewerRole").value;$("roleText").textContent="演示角色："+(currentRole==="Admin A"?"价格管理员 A":"价格管理员 B");renderApproval()}
function calculateQuote(){
let cat=$("qCat").value,o=$("qOrigin").value,d=$("qDest").value,kg=+$("qWeight").value,actual=+$("qActual").value,L=+$("qL").value,W=+$("qW").value,H=+$("qH").value,div=+$("qDivisor").value,marginPct=+$("qMargin").value,compliance=$("qCompliance").value;
if(actual<=0||kg<=0||marginPct<0||marginPct>=100||div<=0){alert("请检查重量、体积系数和毛利率（0至100%）");return}
let vol=L*W*H/div,charge=Math.max(actual,vol);if(Math.abs(kg-charge)>0.01){if(!confirm(`输入计费重量 ${kg} KG 与系统计算重量 ${charge.toFixed(2)} KG 不一致。是否按系统计算重量继续？`))return;kg=charge}
if(compliance==="counterfeit"){alert("该货物已确认属于假冒或未经授权品牌商品，系统停止报价和承运。");return}
if(cat!=="general"&&compliance!=="approved"){alert("带电货物及手机必须完成承运和进口合规审核后才能生成正式报价。");return}
let today=new Date().toISOString().slice(0,10),matches=[];
batches.filter(b=>b.status==="已发布"&&b.from<=today&&b.to>=today).forEach(b=>b.rules.forEach(r=>{if(r.cat===cat&&r.o===o&&r.d===d&&kg>=r.min&&kg<r.max)matches.push({b,r})}));
if(!matches.length){alert("没有找到今天有效且匹配的采购价。请检查批次有效期、机场、类别和自定义重量区间。");return}
matches.sort((a,b)=>b.b.from.localeCompare(a.b.from));let {b,r}=matches[0];
let air=Math.max(kg*r.rate,r.minCharge),other=["qOriginFee","qSurcharge","qDestFee","qCustoms","qDelivery","qRisk"].reduce((s,id)=>s+(+$(id).value||0),0),cost=air+other,sales=cost/(1-marginPct/100),gross=sales-cost,currency=$("qCurrency").value;
let q={id:"Q-"+new Date().getFullYear()+"-"+String(seq++).padStart(5,"0"),batch:b.id,cat,o,d,kg,cost,sales,margin:marginPct,currency,rate:r.rate,supplier:r.supplier,created:new Date().toISOString(),tax:$("qTax").value};
quotes.push(q);renderQuotes();$("quotesNum").textContent=quotes.length;
let out=$("quoteOutput");out.classList.remove("hidden");out.innerHTML=`<h2>报价计算结果 · ${q.id}</h2><div class="notice success">已匹配有效采购价格。此结果为内部销售报价草案，正式发给客户前仍需按公司流程审核。</div><table><tbody>
<tr><td>价格批次</td><td>${esc(b.id)}（${b.from} 至 ${b.to}）</td></tr><tr><td>货物类别 / 航线</td><td>${CAT[cat]} · ${o} → ${d}</td></tr><tr><td>实际重量 / 体积重量 / 计费重量</td><td>${actual.toFixed(2)} / ${vol.toFixed(2)} / ${kg.toFixed(2)} KG</td></tr><tr><td>采购供应商</td><td>${esc(r.supplier)}</td></tr><tr><td>采购空运价</td><td>${fmt(r.rate)}/KG</td></tr><tr><td>空运成本</td><td>${fmt(air)}</td></tr><tr><td>其他物流成本及风险准备金</td><td>${fmt(other)}</td></tr><tr><td>总成本</td><td><b>${fmt(cost)}</b></td></tr><tr><td>目标毛利率</td><td>${marginPct.toFixed(2)}%</td></tr><tr><td><b>客户销售报价</b></td><td class="kpi">${currency} ${sales.toFixed(2)}</td></tr><tr><td>预计毛利</td><td>${fmt(gross)}</td></tr><tr><td>进口税费</td><td>${q.tax==="excluded"?"另计，不含在物流服务报价":"客户税费预存款单独列示"}</td></tr>
</tbody></table><div class="small">报价已保存价格快照：采购单价、供应商、批次、有效期、重量、成本、毛利率和销售价格。${currency!=="RMB"?"外币报价正式上线前还需关联审批汇率快照。":""}</div>`;
}
function renderAll(){render();renderDatabase()}
function newIdAndDates(){let now=new Date(),monday=new Date(now);let dow=(now.getDay()+6)%7;monday.setDate(now.getDate()-dow);let sunday=new Date(monday);sunday.setDate(monday.getDate()+6);let iso=d=>`${d.getFullYear()}-${String(d.getMonth()+1).padStart(2,"0")}-${String(d.getDate()).padStart(2,"0")}`;$("validFrom").value=iso(monday);$("validTo").value=iso(sunday);$("newBatchId").value=makeId()}
document.querySelectorAll("nav button").forEach(btn=>btn.addEventListener("click",()=>{document.querySelectorAll("nav button").forEach(x=>x.classList.remove("active"));btn.classList.add("active");document.querySelectorAll(".page").forEach(x=>x.classList.add("hidden"));$(btn.dataset.page).classList.remove("hidden");renderAll()}));
newIdAndDates();renderAll();
</script></body></html>
