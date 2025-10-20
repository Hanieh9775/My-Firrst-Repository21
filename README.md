import os
import openai
from flask import Flask, request, render_template_string

app = Flask(__name__)
openai.api_key = os.getenv("OPENAI_API_KEY")  # Set your key as an environment variable

HTML_TEMPLATE = """
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>AI Text Summarizer</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
    <style>
        body { background: #f4f6f8; padding: 40px; }
        .container { max-width: 800px; background: white; border-radius: 15px; box-shadow: 0 4px 10px rgba(0,0,0,0.1); padding: 30px; }
        textarea { height: 250px; resize: none; }
        .result { background: #f8f9fa; border-radius: 10px; padding: 15px; white-space: pre-wrap; }
    </style>
</head>
<body>
    <div class="container">
        <h2 class="text-center mb-4">🧠 AI Text Summarizer</h2>
        <form method="post">
            <textarea name="text" class="form-control mb-3" placeholder="Paste your text here..." required></textarea>
            <button class="btn btn-primary w-100">Summarize</button>
        </form>
        {% if summary %}
            <hr>
            <h5>Summary:</h5>
            <div class="result">{{ summary }}</div>
        {% endif %}
    </div>
</body>
</html>
"""

def summarize_text(text):
    prompt = f"Summarize the following text in a clear and concise way:\n\n{text}"
    response = openai.ChatCompletion.create(
        model="gpt-3.5-turbo",
        messages=[{"role": "user", "content": prompt}],
        temperature=0.5,
        max_tokens=250
    )
    return response["choices"][0]["message"]["content"].strip()

@app.route("/", methods=["GET", "POST"])
def index():
    summary = None
    if request.method == "POST":
        text = request.form.get("text")
        summary = summarize_text(text)
    return render_template_string(HTML_TEMPLATE, summary=summary)

if __name__ == "__main__":
    app.run(debug=True)
