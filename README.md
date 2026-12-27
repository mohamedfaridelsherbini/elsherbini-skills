# ElSherbini skills

Two skills for Claude. [اقرأ بالعربي](#بالعربي)

| Skill | What it does |
|---|---|
| `pen-product-design` | Takes a software product from business case to UML, UI design in pen.dev, and code in any language |
| `clear-human-writing` | Writes and edits Arabic or English text so it reads as specific and natural |

## Install

### Claude Code

```bash
claude plugin marketplace add mohamedfaridelsherbini/elsherbini-skills
claude plugin install pen-product-design@elsherbini-skills
claude plugin install clear-human-writing@elsherbini-skills
```

Install one or both. They then work in all your projects.

### Claude app (web or desktop)

1. Go to [claude.ai/plugins](https://claude.ai/plugins) and select **Add**, then **Add marketplace**.
2. Enter `mohamedfaridelsherbini/elsherbini-skills`.
3. Turn on **Sync automatically** to receive updates.
4. Install the skill you want.

To install a single file without updates instead:

1. Download the `SKILL.md` you want:
   - [pen-product-design](plugins/pen-product-design/skills/pen-product-design/SKILL.md)
   - [clear-human-writing](plugins/clear-human-writing/skills/clear-human-writing/SKILL.md)

   Open the link, then select **Download raw file**.
2. Go to [claude.ai/plugins](https://claude.ai/plugins) and select **Add**, then **Upload plugin**.
3. Choose the `SKILL.md` file.

### One project only

```bash
git clone https://github.com/mohamedfaridelsherbini/elsherbini-skills.git
mkdir -p /path/to/your-project/.claude/skills
cp -r elsherbini-skills/plugins/pen-product-design/skills/pen-product-design /path/to/your-project/.claude/skills/
```

Without Git, select **Code**, then **Download ZIP** on the repository page, and copy the same folder.

## Use

Describe the task and Claude picks the skill, or call it by name in Claude Code:

```text
/pen-product-design:pen-product-design Plan a shared family list feature: business rules and UML first.
/clear-human-writing:clear-human-writing Review this email.
```

If you uploaded the skill to the Claude app or copied it into a project, the name is shorter: `/pen-product-design`.

## Update or remove

```bash
claude plugin marketplace update elsherbini-skills
claude plugin update pen-product-design@elsherbini-skills
claude plugin uninstall pen-product-design@elsherbini-skills
```

## بالعربي

الـ repo فيه اتنين skills لـ Claude:

- **`pen-product-design`:** بتمشي معاك من فكرة البيزنس للـ UML والتصميم في pen.dev والكود بأي لغة.
- **`clear-human-writing`:** بتكتب وتراجع النصوص بالعربي والإنجليزي عشان تطلع واضحة وطبيعية.

### التثبيت في Claude Code

```bash
claude plugin marketplace add mohamedfaridelsherbini/elsherbini-skills
claude plugin install pen-product-design@elsherbini-skills
claude plugin install clear-human-writing@elsherbini-skills
```

ثبّت واحدة أو الاتنين، وهيشتغلوا في كل مشاريعك.

### التثبيت في تطبيق Claude

1. افتح [claude.ai/plugins](https://claude.ai/plugins)، ودوس **Add** وبعدها **Add marketplace**.
2. اكتب `mohamedfaridelsherbini/elsherbini-skills`.
3. شغّل **Sync automatically** عشان التحديثات توصلك.
4. ثبّت الـ skill اللي عايزها.

أو نزّل ملف واحد من غير تحديثات:

1. افتح ملف [pen-product-design](plugins/pen-product-design/skills/pen-product-design/SKILL.md) أو [clear-human-writing](plugins/clear-human-writing/skills/clear-human-writing/SKILL.md)، ودوس **Download raw file**.
2. افتح [claude.ai/plugins](https://claude.ai/plugins)، ودوس **Add** وبعدها **Upload plugin**.
3. اختار ملف `SKILL.md`.

### الاستخدام

اطلب اللي عايزه بكلامك، وClaude هيختار الـ skill المناسبة. أو اكتب اسمها في Claude Code:

```text
/pen-product-design:pen-product-design
/clear-human-writing:clear-human-writing
```

## License and credits

- `pen-product-design`: [MIT](plugins/pen-product-design/LICENSE).
- `clear-human-writing`: [CC BY-SA 4.0](plugins/clear-human-writing/LICENSE). It adapts Wikipedia's [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), condensed and reworded, with added Arabic guidance.

This is a personal project. It is not affiliated with pen.dev, Wikipedia or Anthropic.
