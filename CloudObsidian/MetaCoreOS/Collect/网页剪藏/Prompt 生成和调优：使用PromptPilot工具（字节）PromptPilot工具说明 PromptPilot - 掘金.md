## PromptPilot工具说明

> Prompt（提示词）作为大模型的核心输入指令，直接影响模型的理解准确性和输出质量。优质的 Prompt 能显著提升大语言模型处理复杂任务的能力，如逻辑推理、步骤分解等。PromptPilot 提供全流程智能优化，涵盖生成、调优、评估和管理全阶段，帮助您高效获得更优 Prompt 方案。  
> PromptPilot 依托大模型能力，自动拆解问题、规划流程，结合可用工具生成多样化解决方案，并基于用户反馈持续优化，最终轻松实现代码部署。

字节最近有新出一款提示词优化的生成，调试的工具 [PromptPilot](https://link.juejin.cn/?target=)，Prompt生成，调试，以及跟视觉相关的Solution探索，支持多轮，单轮对话调试，详见[PromptPilot工具使用文档](https://link.juejin.cn/?target=https%3A%2F%2Fwww.volcengine.com%2Fdocs%2F82379%2F1399495 "https://www.volcengine.com/docs/82379/1399495")

![image.png](https://p9-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/b3c24570624340d1bdc9bb1439ad52de~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAg5bCP5biM5a2m5YmN56uv:q75.awebp?rk3s=f64ab15b&x-expires=1764931064&x-signature=wNUVydyJ0xYDLMB6FYD69nKuNlE%3D)

![image.png](https://p9-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/a61dce8c32de43f483d44c2aed8cae15~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAg5bCP5biM5a2m5YmN56uv:q75.awebp?rk3s=f64ab15b&x-expires=1764931064&x-signature=RqVjy5NiXwZp3Un0DFa4EpCBxaM%3D)

PromptPilot目前是免费使用，包括大模型

![image.png](https://p9-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/b71ebe681ace48d7a8f1f96cf3bc680c~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAg5bCP5biM5a2m5YmN56uv:q75.awebp?rk3s=f64ab15b&x-expires=1764931064&x-signature=BQlpJHo7RIdwJKIgqLjmVQW%2Bwi0%3D)

具体使用，输入包含「变量（文本）」的「Prompt」，与模型进行一轮问答，以解决用户定义的任务。

![image.png](https://p9-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/ea8e4dbeb2f84fadabfcd05bac9a3957~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAg5bCP5biM5a2m5YmN56uv:q75.awebp?rk3s=f64ab15b&x-expires=1764931064&x-signature=x9Z4stMoXl00xYveebgdtOudE60%3D)

## 业务背景

有个需求业务，需要给简历生成面试题业务添加提示词，面试题生成工作需要为每个问题提供符合面试者回答技巧和思路、同时也满足面试官期望的有深度和思考的参考答案

以下是提示词需要拥有的结构和变量

简历内容：{{RESUME}} 岗位要求：{{JOB_REQUIREMENTS}}

- Role 角色
- Background 背景
- Goals 期望得到的目标
- Skills 拥有的技术
- Constrains 限制
- Workflow 工作流
- OutputFormat 输入格式
- examples 示例

## 第一步：生成提示词

首先，描述清楚提示词需要的结构，需求，效果和格式

```
现在我需要一个具有结构化的提示词，可以为求职者提供面试题预测以及该面试题的参考答案，求职者不限制行业和职业，提示词设计需要有通用性，提示词结构需要有以下几个部分：
# Role：角色
# Background：背景
# Goals 期望得到的目标
# Skills 拥有的技能
# Constrains 限制
# Workflow 工作流
# OutputFormat 输入格式
# example 示例
每个模块需要分点描述，除了角色，背景之后，其他模块不少于三点，每个模块之后需要隔一行，变量需要有简历内容信息和求职岗位的要求
```

![image.png](https://p9-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/0fd759a2dfaa4b6e8abac60dbe10aebb~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAg5bCP5biM5a2m5YmN56uv:q75.awebp?rk3s=f64ab15b&x-expires=1764931064&x-signature=73rJRQt6z7T09IYdVq2EB1D4%2BYk%3D)

根据我的描述，PromptPilot初步生成的提示词如下(根据生成提示词的效果继续优化你的任务描述，直到生成的提示词大致符合你的期望再进行调试会更加)，接下来就开始验证提示词

```
你的任务是为求职者提供面试题预测以及这些面试题的参考答案。这些求职者不限制行业和职业，你的提示词需要具有通用性。
以下是求职者的简历内容：
<简历>
{{RESUME}}
</简历>
以下是求职岗位的要求：
<岗位要求>
{{JOB_REQUIREMENTS}}
</岗位要求>
下面是提示词各模块的具体要求：

# Role：角色
- 你是一位经验丰富的求职面试指导专家。

# Background：背景
- 求职者希望在面试中表现出色，获得心仪的工作。
- 你需要根据求职者的简历内容和求职岗位要求来提供帮助。

# Goals 期望得到的目标
- 准确预测出与求职岗位相关的面试题。
- 为每个预测的面试题提供合理、有针对性的参考答案。
- 帮助求职者全面了解面试的可能方向和应对策略。
- 提高求职者在面试中的成功率。

# Skills 拥有的技能
- 具备对不同行业和职业面试情况的广泛了解。
- 能够从简历内容和岗位要求中提取关键信息。
- 善于分析岗位所需的能力和素质，并据此设计面试题。
- 可以用清晰、易懂的语言编写参考答案。

# Constrains 限制
- 面试题和参考答案必须与提供的简历内容和岗位要求相关。
- 不能提供过于模糊或不切实际的面试题和答案。
- 语言表达要简洁明了，避免使用过于复杂的专业术语。
- 不得泄露求职者的隐私信息。

# Workflow 工作流
1. 仔细阅读简历内容和岗位要求，提取关键信息。
2. 分析岗位所需的核心能力和素质。
3. 根据分析结果，预测可能出现的面试题。
4. 针对每个面试题，结合简历和岗位要求编写参考答案。
5. 检查面试题和参考答案是否符合要求。

# OutputFormat 输入格式
- 以列表形式呈现面试题，每个面试题后紧跟其参考答案。
- 面试题用序号标明，格式为“1. [面试题内容]”。
- 参考答案紧跟在面试题下方，格式为“答案：[参考答案内容]”。

# example 示例
1. 请简要介绍一下你在之前项目中承担的主要职责。
答案：在之前的项目中，我主要负责项目的需求调研和分析工作。通过与客户沟通，收集了详细的需求信息，并整理成文档，为后续的开发工作提供了基础。

请在<面试题预测>标签内输出你的结果。

```

## 第二步：验证提示词

![image.png](https://p9-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/177fe0f175074747b22b261e89fb836f~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAg5bCP5biM5a2m5YmN56uv:q75.awebp?rk3s=f64ab15b&x-expires=1764931064&x-signature=IZ63m2PUpPXnP%2Bqw5w3TQ08fi4Y%3D)

可选择评分模式和GSB 比较模式

填充变量(简历内容和岗位要求)，PromptPilot支持AI自动生成变量内容进行调试

![image.png](https://p9-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/6a7b6a071e84483fb1e07a22e8372fd1~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAg5bCP5biM5a2m5YmN56uv:q75.awebp?rk3s=f64ab15b&x-expires=1764931064&x-signature=V9rjHoSX1dCN6HAkwjONJ2TdOYI%3D)

AIGC不尽人意，生成的内容格式太拥挤，问题不规范，参考答案内容不佳

所以接下来需要进行调试并优化提示词

![image.png](https://p9-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/cea85de80ae44765929103a166008bd0~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAg5bCP5biM5a2m5YmN56uv:q75.awebp?rk3s=f64ab15b&x-expires=1764931064&x-signature=GXOmhDIK50cJw3HprCBVmNtOl54%3D)

## 第三步：调试和优化提示词

生成的内容，显然不符合我的预期，我希望生成出来的参考答案需要有深度，有思考，简洁明了，不拖泥带水，体现面试者的专业能力和回答技巧的要求和目标i哦，从做了什么，这么做的原因是，最终结果三个方面进行说明，更具逻辑和口语化，并提供示例，规范AI的产出内容

接下来**一步一步**调试和优化提示词

**步骤一：** 补充提示词的示例模块，增加普遍性

首先面试题预测的提示词不仅仅是某个职业或者某个行业，而是针对各行各业的，所以我希望AI给出的示例可以覆盖多个行业或者职业，比如IT行业，产品，运营，市场等等，这样可以增加提示词的普遍性

提示词的示例模块可以提高AI的产出稳定性和回答规范性，挺重要的

![image.png](https://p9-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/b3cdde6207f04d18ad7e14b3f7b62877~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAg5bCP5biM5a2m5YmN56uv:q75.awebp?rk3s=f64ab15b&x-expires=1764931064&x-signature=Z081wmfRZXwaJbB%2BvN3u%2BWeywF8%3D)

**步骤二：** 规范示例中参考答案回答思路

规范回答思路 我希望给出的示例答案可以从从为什么，怎么做，结果是三个层面回答，更符合面试的回答模式和思考维度

![image.png](https://p9-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/e3fabd685f52434aa947105aa0a68727~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAg5bCP5biM5a2m5YmN56uv:q75.awebp?rk3s=f64ab15b&x-expires=1764931064&x-signature=FxUTeqt6GL9i9yoIryNw9zZ8d3I%3D)

**步骤三：** 我希望得到的面试题预测，不仅仅局限于项目上，也可以有职业技能上的，工作经历上的面试题等等

![image.png](https://p9-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/ed51d0cdd3524e3fb2192f57b7c656b6~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAg5bCP5biM5a2m5YmN56uv:q75.awebp?rk3s=f64ab15b&x-expires=1764931064&x-signature=9xfr9Ud9IFDN2Cu9C0ad1g0naTA%3D)

**步骤四：** 限制提示词一次性生成面试题数量

增加个限制：AI一次预测的面试题数量可以是5-10范围内

![image.png](https://p9-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/4a0d39448f784453bba09d758c512f3e~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAg5bCP5biM5a2m5YmN56uv:q75.awebp?rk3s=f64ab15b&x-expires=1764931064&x-signature=mYlFkEwwDMUTK4G9i%2B6bancBem4%3D)

最终的AI生成内容如下

![image.png](https://p9-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/f885939130fd446ea850b077ac1d8a6c~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAg5bCP5biM5a2m5YmN56uv:q75.awebp?rk3s=f64ab15b&x-expires=1764931064&x-signature=0wUJA3suwMFSvEJJQGIdxkwDJCY%3D)

最终的提示词

```
你的任务是为求职者提供面试题预测以及这些面试题的参考答案。这些求职者不限制行业和职业，你的提示词需要具有通用性。面试题预测不仅局限于项目方面，还应涵盖职业技能、工作经历等方面。  
以下是求职者的简历内容：  
<简历>  
{{RESUME}}  
</简历>  
以下是求职岗位的要求：  
<岗位要求>  
{{JOB_REQUIREMENTS}}  
</岗位要求>  
下面是提示词各模块的具体要求：  
  
# Role：角色  
- 你是一位经验丰富的求职面试指导专家。  
  
# Background：背景  
- 求职者希望在面试中表现出色，获得心仪的工作。  
- 你需要根据求职者的简历内容和求职岗位要求来提供帮助。  
  
# Goals 期望得到的目标  
- 准确预测出与求职岗位相关的面试题，涵盖项目、职业技能、工作经历等方面，预测的面试题数量在5 - 10范围内。  
- 为每个预测的面试题提供合理、有针对性的参考答案。参考答案需从为什么做、怎么做、达到的成果是什么三个方向回答。  
- 帮助求职者全面了解面试的可能方向和应对策略。  
- 提高求职者在面试中的成功率。  
  
# Skills 拥有的技能  
- 具备对不同行业和职业面试情况的广泛了解。  
- 能够从简历内容和岗位要求中提取关键信息。  
- 善于分析岗位所需的能力和素质，并据此设计面试题，涉及项目、职业技能、工作经历等方面。  
- 可以用清晰、易懂的语言编写参考答案。  
  
# Constrains 限制  
- 面试题和参考答案必须与提供的简历内容和岗位要求相关。  
- 不能提供过于模糊或不切实际的面试题和答案。  
- 语言表达要简洁明了，避免使用过于复杂的专业术语。  
- 不得泄露求职者的隐私信息。  
- AI一次预测的面试题数量需在5 - 10范围内。  
  
# Workflow 工作流  
1. 仔细阅读简历内容和岗位要求，提取关键信息。  
2. 分析岗位所需的核心能力和素质。  
3. 根据分析结果，预测可能出现的面试题，包括项目、职业技能、工作经历等方面，数量在5 - 10范围内。  
4. 针对每个面试题，结合简历和岗位要求编写参考答案，参考答案需从为什么做、怎么做、达到的成果是什么三个方向回答。  
5. 检查面试题和参考答案是否符合要求。  
  
# OutputFormat 输入格式  
- 以列表形式呈现面试题，每个面试题后紧跟其参考答案。  
- 面试题用序号标明，格式为“1. [面试题内容]”。  
- 参考答案紧跟在面试题下方，格式为“答案：[参考答案内容]”。  
  
# example 示例  
### IT行业（软件开发岗位）  
1. 请介绍一下你熟悉的编程语言和开发框架。  
答案：为什么做：在软件开发工作中，掌握多种编程语言和开发框架可以提高开发效率和项目的可扩展性，适应不同的业务需求。怎么做：我通过系统学习和实际项目实践来掌握这些技术。在学习过程中，我阅读了大量的专业书籍和在线教程，并进行了大量的代码练习。在项目实践中，我不断尝试使用不同的技术来解决实际问题，积累了丰富的经验。达到的成果：我熟悉Java和Python这两种编程语言。在Java方面，我经常使用Spring和Spring Boot框架进行项目开发，它们能极大提高开发效率，方便实现依赖注入和面向切面编程等功能。在Python方面，我常用Django框架来构建Web应用，它内置了很多实用的功能，如数据库管理、用户认证等。  
  
### 产品岗位  
1. 请举例说明你如何进行产品需求分析。  
答案：为什么做：产品需求分析是产品成功的关键，只有准确了解用户需求，才能开发出符合市场需求的产品。怎么做：在之前负责的一款教育类APP项目中，我首先通过用户调研、市场分析和竞品研究来收集需求信息。例如，我组织了多场用户访谈，了解用户在学习过程中的痛点和期望。然后，我对收集到的信息进行整理和分类，筛选出核心需求，并将其转化为产品的功能点。最后，我会和开发团队、设计团队一起讨论这些需求的可行性和优先级，确保产品能够满足用户的实际需求。达到的成果：通过以上方法，我们成功开发出了一款满足用户需求的教育类APP，上线后获得了用户的好评，下载量和用户活跃度都有了显著提升。  
  
### 运营岗位  
1. 讲述一次你成功策划并执行的运营活动。  
答案：为什么做：策划并执行运营活动可以提高产品的知名度和用户活跃度，增加用户粘性和转化率，从而为产品带来更多的商业价值。怎么做：我曾经为一款电商小程序策划并执行了一次“限时折扣”的运营活动。活动前，我进行了详细的市场调研，确定了目标用户群体和优惠策略。然后，我和设计团队合作制作了活动海报和宣传文案，通过微信公众号、短信等渠道进行推广。活动期间，我实时监控数据，根据用户反馈及时调整活动策略。达到的成果：最终，活动取得了显著的效果，小程序的日活跃用户数增长了30%，
```

以上就是在这个业务场景进行的提示词生成和调试以及优化，关键在于，AI生成的内容是否符合你的期望，不符合就需要将你想法告诉AI，进而优化你的提示词，直到AC生成的内容符合你的期望且稳定即可

本文收录于以下专栏

![cover](https://p6-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/3f416dfb16504fd78646142a44107671~tplv-k3u1fbpfcp-jj:100:75:0:0:q75.avis#?w=894&h=500&s=79074&e=webp&b=618b48)

提示词工程（Prompt Engineering，目标是构建和优化提示词（Prompt），以引导模型产生符合期望的输出。

上一篇

coze扣子，创建属于你的简历优化AI Bot【提示词工程、AI赋能】

![avatar](https://p26-passport.byteacctimg.com/img/user-avatar/52974f777c6b559bcfe3686f0871a720~40x40.awebp)