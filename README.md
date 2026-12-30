# blender-build-prompt
A prompt helper to tell Claude how to build a 3D model

This Claude skill turns reference images of an object, character or scene into a structured Blender modeling prompt for Claude Code.

You send a reference image. Claude measures it, asks for the purpose (animation, game asset or still render) and the real-world size, and writes a prompt file that Claude Code can follow from an empty Blender scene to a finished model. The skill writes the prompt; it does not build the model itself.

## Install

**Claude app:** download [`blender-build-prompt.skill`](blender-build-prompt.skill) and upload it in Claude's skill settings.

**Claude Code:** copy the `blender-build-prompt` folder into your skills folder:

```
git clone https://github.com/c0olzero/blender-build-prompt.git
mkdir -p ~/.claude/skills
cp -r blender-build-prompt/blender-build-prompt ~/.claude/skills/
```

## Use

Send a reference image and ask for it to be modeled in Blender, for example: "Write a Blender prompt for this car."

## Files

- `blender-build-prompt/SKILL.md`: the skill as readable text
- `blender-build-prompt.skill`: the same skill, packed for upload
