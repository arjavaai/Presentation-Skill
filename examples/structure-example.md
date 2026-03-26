# Annotated Section Structure Example

This shows the anatomy of a well-built presentation section. Use this as a reference when generating HTML.

---

## Example: A "Market Data" Section

```html
<!-- Every content block is a card -->
<section class="card" data-section="2">

    <!-- Card header: always has section number + title + tag pill -->
    <div class="card-header">
        <h3>
            <span class="section-number">2</span>
            India's AI Job Explosion
        </h3>
        <span class="tag">Market Data</span>
    </div>

    <!-- Think-aloud box to frame the section -->
    <div class="think-aloud" data-icon="&#128161;">
        <h4>Stop and Think</h4>
        <p>What does a 51% talent gap actually mean for someone graduating this year?</p>
    </div>

    <!-- Stat cards for numbers — uses grid-3 layout -->
    <div class="grid-3">
        <div class="stat-card">
            <div class="stat-number text-accent">2.9L+</div>
            <div class="stat-label">Active AI jobs in India (2025)</div>
        </div>
        <div class="stat-card">
            <div class="stat-number text-success">32%</div>
            <div class="stat-label">Year-over-year growth in AI roles</div>
        </div>
        <div class="stat-card">
            <div class="stat-number text-warning">51%</div>
            <div class="stat-label">Talent demand-supply gap</div>
        </div>
    </div>

    <!-- Callout for the key takeaway -->
    <div class="callout success">
        <h4>Opportunity</h4>
        <p>India needs 1 million AI professionals but only has half that. This gap is your advantage.</p>
    </div>

</section>
```

---

## Example: An Interactive Quiz Section

```html
<section class="card" data-section="5">
    <div class="card-header">
        <h3><span class="section-number">5</span> Knowledge Check</h3>
        <span class="tag">Quiz</span>
    </div>

    <div class="quiz-container" id="quiz1">
        <p class="quiz-question">Which skill is most valued by employers hiring for AI roles in 2026?</p>
        <div class="quiz-options">
            <div class="quiz-option" onclick="checkQuiz('quiz1', this, false)">
                <span class="letter">A</span>
                <span>Memorising AI model architectures</span>
            </div>
            <div class="quiz-option" onclick="checkQuiz('quiz1', this, true)">
                <span class="letter">B</span>
                <span>Prompt engineering and AI tool integration</span>
            </div>
            <div class="quiz-option" onclick="checkQuiz('quiz1', this, false)">
                <span class="letter">C</span>
                <span>Writing code without any AI assistance</span>
            </div>
            <div class="quiz-option" onclick="checkQuiz('quiz1', this, false)">
                <span class="letter">D</span>
                <span>Having a computer science degree</span>
            </div>
        </div>
        <div class="quiz-feedback" id="quiz1-feedback"></div>
    </div>
</section>
```

---

## Example: A Step-Through Simulator Section

```html
<section class="card" data-section="6">
    <div class="card-header">
        <h3><span class="section-number">6</span> Build Your First AI App</h3>
        <span class="tag">Live Demo</span>
    </div>

    <div class="simulator">
        <div class="sim-header">
            <div class="dot"></div>
            <span style="font-weight: 600;">Step-by-Step: Build with v0.dev</span>
        </div>
        <div class="sim-body">
            <div class="sim-step active" data-step="1">
                <span class="sim-num">1</span>
                <div class="sim-content">
                    <h5>Go to v0.dev</h5>
                    <p>Open v0.dev in your browser — no account needed to start.</p>
                </div>
            </div>
            <div class="sim-step" data-step="2">
                <span class="sim-num">2</span>
                <div class="sim-content">
                    <h5>Type your prompt</h5>
                    <p>Describe the UI you want in plain English. Be specific about layout and purpose.</p>
                </div>
            </div>
            <div class="sim-step" data-step="3">
                <span class="sim-num">3</span>
                <div class="sim-content">
                    <h5>Review and iterate</h5>
                    <p>v0 generates React code. Ask it to change colors, add features, or fix layouts.</p>
                </div>
            </div>
            <div class="sim-step" data-step="4">
                <span class="sim-num">4</span>
                <div class="sim-content">
                    <h5>Deploy with Vercel</h5>
                    <p>Click "Deploy" — your app is live in under 60 seconds with a public URL.</p>
                </div>
            </div>
        </div>
        <div class="sim-controls">
            <button class="sim-btn" id="simPrev" onclick="simStep(-1)" disabled>&#8592; Previous</button>
            <button class="sim-btn primary" id="simNext" onclick="simStep(1)">Next Step &#8594;</button>
            <button class="sim-btn" id="simReset" onclick="simReset()" style="display: none;">Reset</button>
        </div>
    </div>

    <!-- Note: totalSimSteps must be set to 4 in the JS block -->
</section>
```

---

## Naming Convention for Output Files

| Topic | Output filename |
|---|---|
| Prompt Engineering for Beginners | `prompt-engineering.html` |
| Generative AI Masterclass | `generative-ai-masterclass.html` |
| n8n Automation Crash Course | `n8n-automation.html` |
| AI for Marketing Teams | `ai-for-marketing.html` |

Always save to the project root: `C:/Users/princ/OneDrive/Desktop/threeatoms/PPT/`
