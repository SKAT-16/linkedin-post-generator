# 📝 AI LinkedIn Post Approval Workflow (n8n No-Code Workflow)

<p align="center">
  <img src="assets/workflow.png" alt="n8n workflow preview" width="1100"/>
  <br/><br/>
  <img src="assets/gmail.png" alt="Google Sheets overview" width="1000"/>
  <br/>
</p>

This project is a **smart AI-powered LinkedIn post creation and approval system** built entirely within **n8n**, with **zero code** required.  
The workflow allows you to automatically generate LinkedIn posts, create a professional visual for the post using **Google Gemini**, and send an approval email to the user before publishing.

Key capabilities include:

- ✅ Generating professional, insightful, and audience-tailored LinkedIn post text
- 💡 Crafting a strong post title and description
- 🖼️ Creating a brand-consistent marketing-style image via Google Gemini
- 📧 Sending an approval email with post details and image link
- ⚡ Automating the entire content creation and approval process

This workflow demonstrates how **n8n + AI + no-code automation** can streamline content creation, approval, and publishing, eliminating manual bottlenecks for marketing teams or content creators.

---

### ⚙️ Features

- Built entirely in **n8n**, no coding required
- Uses **LLM nodes** (OpenAI, Gemini) to generate structured post text and visual prompts
- Generates a professional marketing-style image automatically using Google Gemini
- Sends a clean HTML approval email with the post title, description, and clickable image link
- Fully customizable to fit different post topics, audiences, or brand aesthetics
- Structured output ready for Google Sheets, Airtable, or social media platforms

---

### 🧩 Example Output

```json
{
  "title": "How AI Workflows Can Transform Content Creation",
  "description": "Built an AI-powered LinkedIn post workflow fully driven by n8n — from idea generation to content creation to approval. Every step is automated using triggers, conditional logic, and AI integrations like Google Gemini, delivering ready-to-post content effortlessly.",
  "image_url": "https://example.com/generated-image.png"
}
```

### System Prompt

\`\`\`
You are an AI agent designed to generate professional LinkedIn posts and visual marketing graphics.

Objective:
Analyze the given topic or content, extract the core message, and produce a LinkedIn post with a strong title, description, and a professional visual prompt.

Input Format:
You will receive:

1. Topic or content summary: {{ $json.topic }}

Output Format:
Return a JSON object with the following structure:

{
"title": "Post Title",
"description": "Post description",
"image_url": "URL of the generated Gemini image"
}

Evaluation Criteria:

- The post must be professional, insightful, and engaging
- The visual prompt must be suitable for a modern LinkedIn aesthetic
- Output should be concise, clear, and directly usable
- Avoid placeholders and unnecessary commentary

Tone & Constraints:

- Maintain a confident, professional, and clear tone
- Follow structured output exactly for programmatic use
- Ensure the image prompt is ready to render in Google Gemini
  \`\`\`

---

### 🚀 Workflow Steps

1. **Post Generation**: AI creates LinkedIn post title and description based on topic input.
2. **Visual Prompt Creation**: Generates a marketing-style prompt for Google Gemini.
3. **Image Generation**: Sends the prompt to Google Gemini to produce a professional image.
4. **Structured Output Parsing**: Converts AI output into a structured JSON for downstream use.
5. **Approval Email**: Sends a clean HTML email with title, description, and image link to the user.
6. **User Action**: User approves or requests changes before publishing.

---

### 🤝 Contributing

Contributions are welcome! You can submit Pull Requests to enhance features or integrate additional AI tools.
