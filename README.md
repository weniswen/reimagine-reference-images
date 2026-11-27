# 🎨 Reimagine Reference Images

*Last updated: November 27, 2026*

An AI skill for turning reference images into fresh visual concepts. It draws inspiration from their style, camera angles, lens characteristics, color relationships, lighting, and composition, then reinterprets those qualities through new subjects, settings, and visual stories.

Start with an image that catches your eye. The workflow helps identify what makes it compelling and turns that inspiration into a new creative direction, with guidance for generating images and refining the results.

Use it for content creation, creative exploration, marketing visuals, wallpapers, and everyday image needs. Whether you are planning a campaign or looking for your next visual idea, a reference image gives you a starting point.

## 🖼️ Examples

Each pair shows the original reference on the left and the reimagined image on the right. The aspect ratio refers to the reimagined image.

### A Touch of Blue in the Wheat

**Impasto oil illustration · 16:9.** Thick, directional strokes carry the motion of green water into a golden wheat field, where a small blue combine cuts a path through the grain.

| Reference | Reimagined result |
| --- | --- |
| <img src="examples/blue-in-the-wheat-reference.png" alt="Two rowers in an orange boat on thickly painted green water" height="220"> | <img src="examples/blue-in-the-wheat-result.png" alt="A blue combine harvester cutting a path through golden wheat" height="220"> |

### Hot Spring Mist at Dawn

**Cinematic landscape photography · 9:16.** The ice cave's interplay of light and shadow becomes a plume of sunrise-lit steam rising from a hot spring against a dark volcanic slope.

| Reference | Reimagined result |
| --- | --- |
| <img src="examples/hot-spring-mist-at-dawn-reference.png" alt="Warm light entering a blue ice cave" height="220"> | <img src="examples/hot-spring-mist-at-dawn-result.png" alt="Golden steam rising from a hot spring against a dark slope" height="220"> |

### Room for Two More Paws

**Candid pet photography · 4:5.** A pile of lounging dogs becomes three cats sharing a small patch of sun, seen from directly above a blue-and-white tiled floor.

| Reference | Reimagined result |
| --- | --- |
| <img src="examples/room-for-two-more-paws-reference.png" alt="Four dogs lounging on a rust-colored corduroy sofa" height="220"> | <img src="examples/room-for-two-more-paws-result.png" alt="Three cats sharing a patch of sun on blue-and-white tiles" height="220"> |

### Prism Light on the Cheek

**Retro beauty editorial · 9:16.** The metallic sparkle of a burgundy profile portrait becomes a stripe of prismatic light across the cheek, with indigo lashes and a mint-green backdrop.

| Reference | Reimagined result |
| --- | --- |
| <img src="examples/prism-light-on-the-cheek-reference.png" alt="A burgundy-toned beauty profile with metallic eye accents" height="220"> | <img src="examples/prism-light-on-the-cheek-result.png" alt="A frontal beauty portrait with indigo lashes and rainbow light on one cheek" height="220"> |

See the [example gallery](examples/README.md) for larger comparisons.

## ✨ What it does

- **Finds the creative idea behind the reference.** Identifies the style, mood, and visual relationships worth preserving.
- **Rebuilds recognizable content and composition.** Checks subject appearance, environment, visual effects, and relationships independently, including distinctive combinations of color, material, and subject.
- **Balances originality with visual appeal.** Reviews the concept, composition, and physical coherence separately, so novelty alone does not determine success.
- **Carries feedback through revisions.** Tracks what you want to keep, what you reject, and what you only want to try.

For example, a playful image of a miniature character navigating oversized everyday objects might inspire a new scene with a different activity, environment, and camera angle. The sense of scale and playful discovery can remain while the visual story changes.

## 💡 Application scenarios

| Who it's for | What you can create |
| --- | --- |
| Marketers and social media managers | Campaign visuals, promotional backgrounds, and social post imagery inspired by a chosen mood or aesthetic. |
| Content creators and bloggers | Article covers, video thumbnail artwork, and illustrations that give a topic a distinctive visual direction. |
| Anyone personalizing their screens | Phone and desktop wallpapers built around favorite colors, atmospheres, or visual themes. |
| Designers and creative teams | Visual explorations and concept images to develop an idea before committing to a direction. |
| Small business owners | Seasonal visuals, website banners, and imagery for brand storytelling. |
| Educators and presenters | Conceptual illustrations and presentation backgrounds that help communicate an idea. |
| Hobbyists and visual explorers | New scenes, imaginative worlds, and personal artwork when inspiration is running low. |

The skill focuses on image artwork. Add final headlines, captions, and layout elements in your preferred design tool, or explicitly request text when generating.

## 🧰 Compatibility and requirements

The same skill folder follows the [Agent Skills format](https://agentskills.io/home). Give the assistant a reference image it can inspect. It can then generate or edit an image with a compatible tool, or give you a ready-to-paste prompt for an external generator. Codex uses its built-in ImageGen by default when available. Image inputs, editing, and supported ratios depend on the tool in your session.

The installation paths below follow the assistants' documentation. Installation and image generation have yet to be tested end to end on every listed assistant.

## 📦 Installation

Keep `SKILL.md` and `references/` together in a folder named `reimagine-reference-images`. `agents/openai.yaml` is optional interface metadata for Codex. For a folder-based install, clone or copy the skill into the directory in the table. These commands install it for your Codex user on macOS or Linux.

```sh
mkdir -p ~/.agents/skills
git clone https://github.com/weniswen/reimagine-reference-images.git \
  ~/.agents/skills/reimagine-reference-images
```

For clients that accept ZIP uploads, create a folder named `reimagine-reference-images` and copy `SKILL.md` and `references/` into it. Compress that folder as `reimagine-reference-images.zip`.

| Assistant | Install or open | Use with a reference image | Guide |
| --- | --- | --- | --- |
| ChatGPT with Skills enabled | Open **Plugins → Skills → Add → Upload from your computer** and upload the skill package. | Type `@`, select `reimagine-reference-images`, then enter your ratio or brief. | [Install](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) · [Invoke](https://learn.chatgpt.com/docs/skills-and-plugins) |
| Codex CLI or IDE extension | Use `~/.agents/skills/reimagine-reference-images/` for a personal install or `.agents/skills/reimagine-reference-images/` inside a project. | `$reimagine-reference-images 16:9` | [Codex skills](https://learn.chatgpt.com/docs/build-skills) |
| Claude Code | Use `~/.claude/skills/reimagine-reference-images/` for a personal install or `.claude/skills/reimagine-reference-images/` inside a project. | `/reimagine-reference-images 16:9` | [Claude Code skills](https://code.claude.com/docs/en/skills) |
| Claude (chat) | Enable code execution and file creation, then upload the ZIP through **Customize → Skills → Create skill → Upload a skill**. Enable the uploaded skill. | `Use the reimagine-reference-images skill. 16:9.` | [Claude skills](https://support.claude.com/en/articles/12512180-use-skills-in-claude) |
| Grok Build | Use `~/.grok/skills/reimagine-reference-images/` for a personal install or `.grok/skills/reimagine-reference-images/` inside a project. | Give Grok Build access to the reference and run `/reimagine-reference-images 16:9`. | [Grok Build skills](https://docs.x.ai/build/features/skills-plugins-marketplaces) |
| Grok Chat / Grok Imagine | Open Grok Chat or Imagine. | In Chat, attach the reference and paste the [standalone request](#use-without-installing-a-skill). To generate in Imagine, ask Chat for a prompt only, then paste it into Imagine and add the reference if the prompt calls for it. | [Grok image generation](https://x.ai/grok/use-cases/image-generation) · [Image uploads and editing](https://x.ai/grok/use-cases/image-editing) |
| Cursor | Use `.cursor/skills/reimagine-reference-images/` inside your project or `~/.cursor/skills/reimagine-reference-images/` for local personal use. | `/reimagine-reference-images 16:9` in Agent chat. | [Cursor skills](https://cursor.com/docs/skills) |
| WorkBuddy | Open **专家·技能·连接器 → 技能 → 添加技能 → 上传技能** and import the local skill package. | `Use the reimagine-reference-images skill. 16:9.` | [WorkBuddy skills](https://www.codebuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Skills-Market) |
| OpenClaw | Put the folder in `skills/reimagine-reference-images/` under your OpenClaw workspace. Run `openclaw skills list` to check that it loaded. | `/skill reimagine-reference-images 16:9` | [OpenClaw skills](https://docs.openclaw.ai/tools/creating-skills) |
| Any image-capable chat without skill installation | Start a chat and attach a reference image. | Paste the [standalone request](#use-without-installing-a-skill). | |

Assistants with the xAI image API connected can use Grok Imagine Image 2.0 (`grok-imagine-image-2.0`) to generate or edit images. If Grok Build has no suitable image tool, it can prepare a prompt for Grok Imagine. [Grok Imagine API documentation](https://docs.x.ai/developers/model-capabilities/imagine)

## 🚀 How to use

### 1. Add a reference image

Attach an image or provide a path the assistant can access. A reference image and an aspect ratio are enough to get started.

### 2. Invoke the skill

The examples use an `@` skill mention. Select the skill from the picker, then type the rest of the request. For other skill commands, use the invocation in the installation table. For chat workflows without an installed skill, use the [standalone request](#use-without-installing-a-skill).

**When you want the assistant to find the idea**, give it only the ratio. It will use the reference to choose a new subject, setting, and composition in the same broad visual category.

```text
@reimagine-reference-images 16:9
```

**When you have a direction in mind**, give the ratio and the decisions you want to make yourself.

```text
@reimagine-reference-images 4:5
Set the scene in a late-night laundromat with an unbranded vending
machine as the main subject. Keep the reference's Y2K palette and tactile
surfaces. Use an eye-level wide shot. No people, text, or logos.
```

Say “prompt only” if you plan to generate the image yourself. The skill also returns a ready-to-paste prompt when a suitable image tool is unavailable. It includes your ratio and any instructions for attaching a reference or edit target. You can bring the rendered image back for review.

### 3. Refine the result

Give concrete feedback about what works and what needs to change:

```text
Keep the color palette and sense of motion. The person dominates
the frame too much. Make the environment the main visual focus
and keep the person as a smaller, active participant.
```

When you like an image and want a narrow edit, attach or identify that result explicitly:

```text
Edit this generated image. Keep the composition, lighting, and
colors. Only reduce how clearly the face is visible, using a
natural side angle or occlusion.
```

By default, the original reference guides a fresh interpretation. Explicitly selecting a generated result for editing tells the agent to preserve its successful elements while making the requested correction.

### Use without installing a skill

Attach a reference image and paste this request into a chat that can inspect it. Change the ratio or add your own constraints before sending.

```text
Reimagine the attached image as a new 16:9 image. Identify what makes the
reference work, then carry forward its broad visual category, mood,
and style. Invent a different subject, setting, action, and composition
that capture the same appeal. Give the scene a clear focal point, a
readable light direction, and a believable cue of motion. Omit text,
logos, and watermarks.

If you have a suitable image tool, generate the image and inspect it
against the brief. Otherwise give me a one-sentence concept and one
complete, ready-to-paste image prompt, including the 16:9 ratio. Say
separately whether I should attach the reference in the generator.
```

## 🔄 How the workflow works

1. **Read the reference:** identify its category, style, visual energy, and central creative idea.
2. **Choose what to preserve:** define a small set of traits that explain its appeal.
3. **Design a new concept:** explore different subjects, relationships, environments, and compositions.
4. **Generate or deliver the prompt:** review structural difference, aesthetic appeal, and execution quality once a rendered image is available.
5. **Revise with feedback:** address the cause of a weak result and retain accepted decisions.

The default workflow preserves the broad image category and keeps one visual center legible through a local brightness or color difference. It gives the focal subject room on all four sides, uses a readable light direction, and includes a visible element that could move. Palette intensity, subject scale, and face visibility follow the scene and shot. Environments and still-life scenes can stand on their own.

Text and logos are omitted unless requested. Providing a reference with only an aspect ratio requests a fresh reimagining in that format; it does not request a crop, resize, or outpaint of the original scene.

## 📂 Repository guide

| File | Purpose |
| --- | --- |
| [SKILL.md](SKILL.md) | Core instructions and the complete creative workflow. |
| [agents/openai.yaml](agents/openai.yaml) | Optional Codex display name and default invocation prompt. |
| [references/originality-playbook.md](references/originality-playbook.md) | Guidance for transforming concepts and recognizable relationships. |
| [references/visual-quality.md](references/visual-quality.md) | Aesthetic defaults, composition guidance, and physical coherence checks. |
| [references/cinematic-reference-guide.md](references/cinematic-reference-guide.md) | Practical examples of shot scale, directional light, motion, and subject separation. |
| [references/validation-checklist.md](references/validation-checklist.md) | Review criteria for generated images. |
| [examples/](examples/) | Reference-to-result examples from real skill use. |
