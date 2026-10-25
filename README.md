# Java中国戏曲文化传播系统

> 🎓 **计算机毕业设计 · Java中国戏曲文化传播系统**
>
> 本仓库只放**项目介绍 + 运行截图**（截图是站点带水印的原图，存在仓库 `images/` 里）。
>
> 👉 **完整可运行源码 / 数据库脚本 / 部署文档：[点我获取](https://geekcode.top/archives/Java%E4%B8%AD%E5%9B%BD%E6%88%8F%E6%9B%B2%E6%96%87%E5%8C%96%E4%BC%A0%E6%92%AD%E7%B3%BB%E7%BB%9F?utm_source=github)**
>
> 💬 咨询微信：**ir9372**　|　🌐 更多项目：[极客代码 geekcode.top](https://geekcode.top/?utm_source=github)
>
> 📌 项目详情页：<https://geekcode.top/archives/Java%E4%B8%AD%E5%9B%BD%E6%88%8F%E6%9B%B2%E6%96%87%E5%8C%96%E4%BC%A0%E6%92%AD%E7%B3%BB%E7%BB%9F?utm_source=github>


<table><td width="230" align="center"><a href="https://geekcode.top/?utm_source=github"><img src="images/09.jpg" alt="微信名片" width="220"></a><br><b>扫码加微信 ir9372</b></td><td valign="middle">📦 源码 = 项目介绍 + 全部运行截图 + 数据库 + 部署文档<br>👉 点上方任意截图，直接跳到 <b>极客代码 geekcode.top</b> 详情页</td></table>

---

<h1>Java中国戏曲文化传播系统</h1>
<h2>项目概述</h2>
<p>本项目名为“Java中国戏曲文化传播系统”，旨在通过数字化手段促进中国传统戏曲文化的传播与普及。系统采用前后端分离架构，核心功能涵盖戏曲分类管理、艺术家资料展示、音视频播放及互动评论等模块。前台面向广大戏曲爱好者与普通用户，提供内容浏览、注册登录及个人中心服务；后台面向管理员，实现对用户、内容、评论及系统配置的全方位管理。技术栈基于 Spring Boot、MyBatis-Plus 和 Shiro，确保系统的高性能与安全可控，适用于文化机构、教育平台或线上戏曲资源库的建设场景。</p>
<h2>技术架构</h2>
<h3>1. 总体架构</h3>
<p>系统采用 Vue + Spring Boot 的前后端分离模式（vue-separate）。前端负责页面渲染与交互逻辑，通过 HTTP 请求与后端通信；后端负责业务逻辑处理、数据持久化及安全控制。</p>
<h3>2. 核心技术选型</h3>
<ul>
<li><strong>后端框架</strong>：使用 <code>spring-boot-starter-web</code> 构建 RESTful API，利用其自动配置特性简化开发流程。</li>
<li><strong>持久层</strong>：集成 <code>mybatis-plus</code> 与 <code>mybatis-spring-boot-starter</code>，提供高效的 CRUD 操作能力，并通过 <code>mysql-connector-java</code> 连接 MySQL 数据库。</li>
<li><strong>安全框架</strong>：引入 <code>shiro-spring</code> 进行身份认证与权限管理，保障用户信息与后台管理的安全性。</li>
<li><strong>辅助组件</strong>：使用 <code>commons-lang3</code> 处理通用工具类，<code>validation-api</code> 进行参数校验，<code>protobuf-java</code> 用于高性能数据传输序列化。</li>
</ul>
<h3>3. 数据库设计要点</h3>
<p>数据库主要包含以下核心实体表（根据路由推断）：</p>
<ul>
<li><strong>用户表 (<code>yonghu</code>)</strong>：存储前台注册用户信息。</li>
<li><strong>管理员表 (<code>users</code>)</strong>：存储后台管理员账号信息。</li>
<li><strong>内容表</strong>：包括 <code>xiqufenlei</code> (戏曲分类)、<code>shipinbofang</code> (视频播放)、<code>yinpinbofang</code> (音频播放)、<code>yishujia</code> (艺术家)、<code>news</code> (资讯)。</li>
<li><strong>互动表</strong>：包括 <code>discussshipinbofang</code> (视频评论)、<code>discussyinpinbofang</code> (音频评论)、<code>storeup</code> (收藏记录)。</li>
<li><strong>配置表 (<code>config</code>)</strong>：存储系统基础配置参数。</li>
</ul>
<h2>功能模块</h2>
<h3>1. 前台用户端</h3>
<p>前台主要面向普通用户，提供内容浏览与个人管理服务。</p>
<ul>
<li><strong>首页与导航</strong>：展示最新资讯、热门戏曲分类及推荐内容。</li>
<li><strong>用户注册与登录</strong>：提供 <code>/yonghuRegister</code> 入口，支持新用户注册及现有用户登录。</li>
<li><strong>个人中心 (<code>/index/yonghuCenter</code>)</strong>：</li>
<li><strong>个人信息管理</strong>：查看和修改个人资料 (<code>/index/yonghuDetail</code>, <code>/index/yonghuAdd</code>)。</li>
<li><strong>我的收藏</strong>：查看已收藏的戏曲内容 (<code>/index/storeupList</code>)。</li>
<li><strong>戏曲资源浏览</strong>：</li>
<li><strong>戏曲分类</strong>：浏览分类列表 (<code>/index/xiqufenleiList</code>)，查看详情 (<code>/index/xiqufenleiDetail</code>)，新增分类信息 (<code>/index/xiqufenleiAdd</code>)。</li>
<li><strong>艺术家介绍</strong>：查看艺术家列表 (<code>/index/yishujiaList</code>)，详情 (<code>/index/yishujiaDetail</code>)，及新增艺术家资料 (<code>/index/yishujiaAdd</code>)。</li>
<li><strong>视频播放</strong>：浏览视频列表 (<code>/index/shipinbofangList</code>)，观看视频详情 (<code>/index/shipinbofangDetail</code>)，上传或添加视频 (<code>/index/shipinbofangAdd</code>)。</li>
<li><strong>音频播放</strong>：浏览音频列表 (<code>/index/yinpinbofangList</code>)，收听音频详情 (<code>/index/yinpinbofangDetail</code>)，上传或添加音频 (<code>/index/yinpinbofangAdd</code>)。</li>
<li><strong>新闻资讯</strong>：查看系统发布的最新动态与公告 (<code>/index/newsList</code>)。</li>
</ul>
<h3>2. 后台管理端</h3>
<p>后台面向管理员，提供全面的数据管理与系统维护功能。</p>
<ul>
<li><strong>系统登录</strong>：管理员通过专属登录页进入后台管理系统。</li>
<li><strong>用户管理</strong>：对前台注册用户 (<code>/yonghu</code>) 进行增删改查及状态管理。</li>
<li><strong>内容管理</strong>：</li>
<li><strong>戏曲分类管理</strong>：维护 <code>/xiqufenlei</code> 数据，定义戏曲种类标签。</li>
<li><strong>艺术家管理</strong>：维护 <code>/yishujia</code> 数据，更新艺术家简介与照片。</li>
<li><strong>视频管理</strong>：审核与管理 <code>/shipinbofang</code> 视频资源。</li>
<li><strong>音频管理</strong>：审核与管理 <code>/yinpinbofang</code> 音频资源。</li>
<li><strong>新闻管理</strong>：发布与维护 <code>/news</code> 资讯内容。</li>
<li><strong>互动管理</strong>：</li>
<li><strong>视频评论管理</strong>：审核、删除或删除违规的视频评论 (<code>/discussshipinbofang</code>)。</li>
<li><strong>音频评论管理</strong>：审核、删除或删除违规的音频评论 (<code>/discussyinpinbofang</code>)。</li>
<li><strong>系统配置</strong>：管理 <code>/config</code> 全局参数，如站点名称、Logo、联系方式等。</li>
<li><strong>管理员管理</strong>：维护后台管理员账户 (<code>/users</code>)，包括创建新管理员、重置密码等。</li>
</ul>
<h2>用户角色与权限</h2>
<p>系统主要包含两类角色：<strong>普通用户</strong>与<strong>管理员</strong>。</p>
<table>
<thead>
<tr>
<th align="left">角色</th>
<th align="left">访问范围</th>
<th align="left">具体权限描述</th>
</tr>
</thead>
<tbody><tr>
<td align="left"><strong>普通用户</strong></td>
<td align="left">前台页面</td>
<td align="left">1. <strong>注册/登录</strong>：拥有独立的注册入口。2. <strong>内容浏览</strong>：可查看所有公开的戏曲分类、艺术家、视频、音频及新闻。3. <strong>互动操作</strong>：可对视频和音频发表评论，可将喜欢的内容加入收藏夹。4. <strong>个人中心</strong>：仅能管理自己的个人信息、查看自己的收藏列表。</td>
</tr>
<tr>
<td align="left"><strong>管理员</strong></td>
<td align="left">后台管理系统</td>
<td align="left">1. <strong>全量数据管理</strong>：拥有对所有业务表（用户、分类、艺术家、视频、音频、新闻）的增删改查权限。2. <strong>评论审核</strong>：有权查看、编辑或删除所有用户的视频及音频评论。3. <strong>用户管理</strong>：可查看、禁用或重置前台用户账号。4. <strong>系统配置</strong>：拥有修改系统全局配置参数的权限。5. <strong>自身管理</strong>：可管理其他管理员账号。</td>
</tr>
</tbody></table>
<p><em>注：根据提供的路由信息，未提及教师、学生等其他特定角色，故仅列出上述两种角色。</em></p>
<h2>项目特色与创新点</h2>
<ol>
<li><strong>多维度的戏曲资源呈现</strong>：不仅支持文本和图片的分类展示，还集成了视频 (<code>shipinbofang</code>) 和音频 (<code>yinpinbofang</code>) 的多媒体播放功能，符合现代用户对沉浸式文化体验的需求。</li>
<li><strong>完善的互动社区机制</strong>：针对视频和音频分别设计了独立的评论模块 (<code>discussshipinbofang</code>, <code>discussyinpinbofang</code>)，增强了用户之间的交流氛围，提升了平台的活跃度。</li>
<li><strong>标准化的艺术家人物档案</strong>：设有专门的艺术家 (<code>yishujia</code>) 管理模块，有助于建立权威、系统的戏曲人物数据库，便于用户深入了解戏曲传承脉络。</li>
<li><strong>前后端分离的安全架构</strong>：结合 Shiro 框架实现细粒度的权限控制，确保前台用户数据隐私与后台管理操作的安全隔离，符合企业级应用的安全规范。</li>
</ol>
<h2>部署环境</h2>
<p>运行本系统需要以下软件环境支持：</p>
<ul>
<li><strong>JDK</strong>：建议版本 JDK 1.8 及以上（Spring Boot 兼容性要求）。</li>
<li><strong>数据库</strong>：MySQL 5.7 或 MySQL 8.0+，需安装并启动服务。</li>
<li><strong>Web 服务器</strong>：内置 Tomcat（由 Spring Boot 自动加载），无需单独安装外部 Tomcat。</li>
<li><strong>前端环境</strong>：Node.js (建议 LTS 版本) 和 npm/yarn，用于编译 Vue 前端代码。</li>
<li><strong>浏览器</strong>：Chrome, Firefox, Edge 等现代主流浏览器。</li>
<li><strong>操作系统</strong>：Windows, Linux (CentOS/Ubuntu), macOS 均可。</li>
</ul>
<h2>五、技术特性</h2>
<ul>
<li>前后端分离架构，前端独立部署</li>
<li>使用 MyBatis-Plus 简化数据访问层开发</li>
<li>集成 Shiro 权限框架实现角色权限控制</li>
</ul>
<h2>六、功能模块截图</h2>
<h3>后台管理端</h3>
<h4>后台-登录页</h4>
<p><a href="https://geekcode.top/archives/Java%E4%B8%AD%E5%9B%BD%E6%88%8F%E6%9B%B2%E6%96%87%E5%8C%96%E4%BC%A0%E6%92%AD%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/01.jpg" alt="后台-登录页"></a></p>
<h4>后台-视频播放</h4>
<p><a href="https://geekcode.top/archives/Java%E4%B8%AD%E5%9B%BD%E6%88%8F%E6%9B%B2%E6%96%87%E5%8C%96%E4%BC%A0%E6%92%AD%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/02.jpg" alt="后台-视频播放"></a></p>
<h4>后台-视频播放评论</h4>
<p><a href="https://geekcode.top/archives/Java%E4%B8%AD%E5%9B%BD%E6%88%8F%E6%9B%B2%E6%96%87%E5%8C%96%E4%BC%A0%E6%92%AD%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/03.jpg" alt="后台-视频播放评论"></a></p>
<h4>页面-首页</h4>
<p><a href="https://geekcode.top/archives/Java%E4%B8%AD%E5%9B%BD%E6%88%8F%E6%9B%B2%E6%96%87%E5%8C%96%E4%BC%A0%E6%92%AD%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/04.jpg" alt="页面-首页"></a></p>
<h4>后台-戏曲分类</h4>
<p><a href="https://geekcode.top/archives/Java%E4%B8%AD%E5%9B%BD%E6%88%8F%E6%9B%B2%E6%96%87%E5%8C%96%E4%BC%A0%E6%92%AD%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/05.jpg" alt="后台-戏曲分类"></a></p>
<h4>后台-戏曲资料</h4>
<p><a href="https://geekcode.top/archives/Java%E4%B8%AD%E5%9B%BD%E6%88%8F%E6%9B%B2%E6%96%87%E5%8C%96%E4%BC%A0%E6%92%AD%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/06.jpg" alt="后台-戏曲资料"></a></p>
<h4>后台-艺术家</h4>
<p><a href="https://geekcode.top/archives/Java%E4%B8%AD%E5%9B%BD%E6%88%8F%E6%9B%B2%E6%96%87%E5%8C%96%E4%BC%A0%E6%92%AD%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/07.jpg" alt="后台-艺术家"></a></p>
<h4>后台-用户</h4>
<p><a href="https://geekcode.top/archives/Java%E4%B8%AD%E5%9B%BD%E6%88%8F%E6%9B%B2%E6%96%87%E5%8C%96%E4%BC%A0%E6%92%AD%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/08.jpg" alt="后台-用户"></a></p>

---

## 获取完整源码

| 项目 | 说明 |
| --- | --- |
| 项目名 | Java中国戏曲文化传播系统 |
| 运行截图 | 本文 8 张（站点带水印原图，仓库 `images/` 目录） |
| 完整源码 | [https://geekcode.top/archives/Java%E4%B8%AD%E5%9B%BD%E6%88%8F%E6%9B%B2%E6%96%87%E5%8C%96%E4%BC%A0%E6%92%AD%E7%B3%BB%E7%BB%9F?utm_source=github](https://geekcode.top/archives/Java%E4%B8%AD%E5%9B%BD%E6%88%8F%E6%9B%B2%E6%96%87%E5%8C%96%E4%BC%A0%E6%92%AD%E7%B3%BB%E7%BB%9F?utm_source=github) |
| 咨询微信 | **ir9372**（备注：jingpin-yuanma） |
| 更多项目 | [极客代码 geekcode.top](https://geekcode.top/?utm_source=github) |

> 需要源码、部署、改配置、跑不起来等问题，加微信 ir9372 沟通，说明项目名即可。
