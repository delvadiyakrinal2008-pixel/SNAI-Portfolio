# Krinal Delvadiya — B.Tech CSE (AI &amp; ML) Portfolio

Personal developer portfolio for Krinal Delvadiya, first-year student pursuing B.Tech in Computer Science and Engineering (AI & ML) at Newton School of Technology (NST), Ajeenkya DY Patil University (ADYPU).

## Academic Information
- **Full Name:** Krinal Delvadiya
- **Degree:** B.Tech in Computer Science and Engineering (AI & ML)
- **Institution:** Newton School of Technology (NST)
- **University:** Ajeenkya DY Patil University (ADYPU)
- **Academic Joining Year:** 2026
- **Expected Graduation Year:** 2030
- **Current Academic Status:** First-year student
- **Email:** delvadiyakrinal2008@gmail.com
- **GitHub:** https://github.com/delvadiyakrinal2008-pixel

---

## Featured Projects (Academic Evaluation Rubric)

### Project 1: Perplexity Explorer
- **Live Demo:** [https://hilarious-crostata-8bc267.netlify.app/](https://hilarious-crostata-8bc267.netlify.app/)
- **GitHub Repository:** [https://github.com/delvadiyakrinal2008-pixel/perplexity](https://github.com/delvadiyakrinal2008-pixel/perplexity)

#### A. Problem Statement
Autoregressive language models evaluate text by generating probability distributions over large vocabularies. However, beginners and students in Natural Language Processing often struggle to understand how tokenization, raw model logits, and conditional token probabilities combine into a single summary metric: **perplexity**. Students frequently treat perplexity as an abstract benchmark number rather than understanding its mathematical foundation as the exponentiated average negative log-likelihood—representing the model's effective branching factor (the number of equally likely tokens among which it must choose). Traditional textbook explanations obscure how subword tokenization splits words, how unnormalized logits convert into normalized probabilities via softmax, and why low-probability words drastically increase perplexity. Perplexity Explorer provides an interactive, browser-native exploratory laboratory where learners input arbitrary sentences, inspect subword decomposition, observe real-time next-token probability distributions under a real language model, and witness how predictability directly affects perplexity.

#### B. Solution Architecture
The application implements an end-to-end client-side causal language modeling pipeline with zero backend dependencies:
```
User Text Input → Tokenization → Model Inference → Logits Processing → Probability Distribution → Next-Token Prediction → Perplexity Calculation → Results Visualization
```
1. **User Text Input & Conditioning:** The user inputs an arbitrary sentence. The Hugging Face Transformers.js `AutoTokenizer` encodes the string and prepends GPT-2's start marker (`START_TOKEN_ID: 50256 <|endoftext|>`), ensuring the initial user token receives an authentic conditional prior probability $P(t_1 \mid \text{<|endoftext|>})$.
2. **Model Inference:** The token sequence is packed into an int64 tensor with an attention mask and evaluated by `AutoModelForCausalLM` using `Xenova/distilgpt2` (8-bit quantized ONNX). Inference executes directly in the browser via WebAssembly and ONNX Runtime Web.
3. **Logits Processing:** Raw logits are processed position-by-position using a custom numerically stable `logSoftmaxRow()` function with max-logit subtraction ($\ln P(j) = \text{logit}_j - (\max + \ln \sum \exp(\text{logit}_k - \max))$) to prevent floating-point overflow.
4. **Probability & Perplexity Calculation:** For each token position $i$, conditional log-probabilities are converted into probabilities $P(t_i)$. Overall perplexity is computed as the geometric mean of inverse probabilities:
   $$PP = \exp\left(\frac{1}{N} \sum_{i=1}^N -\ln P(t_i)\right) = \left(\prod_{i=1}^N \frac{1}{P(t_i)}\right)^{1/N}$$
5. **Next-Token Prediction & Results Visualization:** Logits at the final token position are normalized across the 50,257-token vocabulary, sorted descending, and rendered as top-8 candidate continuations with proportional probability bars.

#### C. Technology Stack
- **HTML5 & CSS3:** Responsive UI with custom properties, CSS Grid, and accessible typography.
- **JavaScript (ES6+ Modules):** Native client-side application logic.
- **Hugging Face Transformers.js v3:** In-browser machine learning runtime (`@huggingface/transformers@3`).
- **Language Model:** DistilGPT-2 (`Xenova/distilgpt2`, 8-bit quantized ONNX).
- **Execution Engine:** ONNX Runtime Web via WebAssembly (100% client-side, zero backend).

#### D. Individual Contribution
- Designed and built the responsive single-page web application.
- Integrated Hugging Face Transformers.js to execute quantized DistilGPT-2 client-side in the browser.
- Implemented model loading with asynchronous status indicators and download progress callbacks.
- Designed the tokenization pipeline with GPT-2 `<|endoftext|>` start token insertion so the initial token receives an authentic conditional prior probability.
- Implemented numerically stable log-softmax calculation preventing floating-point overflow.
- Developed the exact mathematical perplexity calculation and transparent multi-step breakdown display.
- Built the top-8 next-token candidate ranking and visual probability distribution bar graph.
- Created the standalone manual probability sandbox ("Try it by hand") with customizable rows and presets ("I love Python", "All 1/8", "One surprising word").
- Tested and verified model outputs across predictable and deliberately ungrammatical English sequences.

#### E. Setup Instructions, Model Requirements & Limitations
- **Local Setup:** Clone the repository and run:
  ```bash
  python3 -m http.server 8000
  ```
  Then open `http://localhost:8000` in your web browser.
- **Model Loading Requirements:** Requires an internet connection on first visit to download the quantized ONNX model files (~80 MB) to browser cache, and a modern browser with WebAssembly support.
- **Limitations:** 8-bit quantized DistilGPT-2 (82M parameters) is optimized for educational latency and in-browser execution; predictions reflect pre-training continuation rather than instruction-following chat alignment.

---

### Project 2: LLM Pipeline Explorer
- **Live Demo:** [https://kaleidoscopic-banoffee-46ce7e.netlify.app/](https://kaleidoscopic-banoffee-46ce7e.netlify.app/)
- **GitHub Repository:** [https://github.com/delvadiyakrinal2008-pixel/LLM-Pipeline-Explorer](https://github.com/delvadiyakrinal2008-pixel/LLM-Pipeline-Explorer)

#### A. Problem Statement
Beginners and students frequently treat Large Language Models as impenetrable "black boxes", failing to understand the foundational data transformations that occur before neural network layers process text. Students struggle to conceptualize how continuous text is segmented into discrete tokens, how vocabulary indices are assigned, why special tokens (`[PAD]` and `[UNK]`) are necessary for tensor alignment and out-of-vocabulary fallback, how words and sentences are translated into dense numerical vector representations, and how cosine similarity measures semantic relatedness in vector space. Without interactive visual tools, these core concepts remain abstract mathematical formulas. LLM Pipeline Explorer bridges this educational gap by providing an interactive pipeline workbench where students can inspect and manipulate every step from raw text to 3D spatial vector geometry.

#### B. Solution Architecture
The application is architected as a self-contained, browser-native educational workbench:
```
Text Input / Corpus → Tokenization → Vocabulary Mapping → Vector Representation → Cosine Similarity → Semantic Visualization → Results Display
```
1. **Corpus Processing & Vocabulary Construction:** Training corpus text is parsed through a regex tokenizer to normalize punctuation and contractions. Words are counted and sorted by frequency into a vocabulary table, reserving ID 0 for `[PAD]` and ID 1 for `[UNK]`.
2. **Sentence Tokenization & Subword Simulation:** User sentences are tokenized against the active vocabulary. Known tokens receive unique color-coded badges; out-of-vocabulary tokens map to `[UNK]` and trigger an educational subword simulation demonstrating iterative prefix/suffix segmentation.
3. **Dense Vector Construction (Educational Lexicon):** Each token is mapped to an illustrative 8-dimensional semantic feature vector spanning curated dimensions (Canine, Feline, Animal, Active Play, Rest/Calm, AI/ML, Data/Patterns, Computation). Out-of-lexicon words utilize a deterministic 32-bit FNV-1a hash (`hashWordToVector()`). Vectors are summed across sentence tokens and normalized via L2 norm ($\|\mathbf{v}\| = 1.0$).
4. **Cosine Similarity Calculation:** Mathematical similarity between sentence vectors is computed as $\cos(\mathbf{u}, \mathbf{v}) = (\mathbf{u} \cdot \mathbf{v}) / (\|\mathbf{u}\| \|\mathbf{v}\|)$ and rendered into an interactive matrix.
5. **3D Spatial Canvas Projection:** Vectors are projected onto semantic contrast axes and rendered on an HTML5 Canvas 2D surface via trigonometric Euler matrix rotations, supporting mouse-drag orbital camera control.

#### C. Technology Stack
- **HTML5 & CSS3:** Semantic markup, CSS custom properties, and responsive CSS Grid layout.
- **Vanilla JavaScript (ES6+):** Object-oriented state management and data processing.
- **HTML5 Canvas 2D API:** 3D perspective projection and orbital camera math without external graphics engines.
- **Zero External Dependencies:** No npm packages, external build tools, or server requirements.

#### D. Individual Contribution
- Conceived, architected, and built the complete interactive educational dashboard from scratch.
- Implemented text normalization, regex token extraction, and frequency-ranked vocabulary generation with reserved special tokens (`[PAD]` at ID 0, `[UNK]` at ID 1).
- Created the token chip visualization system with dynamic color palette generation and token-to-ID mapping display.
- Developed the educational subword breakdown simulator demonstrating prefix/suffix/n-gram splitting for out-of-vocabulary words.
- Designed the 8-dimensional illustrative semantic lexicon, implemented the FNV-1a hash algorithm for deterministic out-of-vocabulary vector generation, and coded L2 vector normalization.
- Implemented mathematical cosine similarity calculation and interactive pairwise similarity matrix.
- Programmed the pure Canvas 2D 3D vector space visualizer, including Euler angle transformation, perspective projection, camera orbit, mouse interaction, and node raycasting.
- Styled the complete interface with modern accessible design and responsive breakpoints.

#### E. Setup Instructions, Technical Accuracy & Limitations
- **Local Setup:** Standalone web application with zero external dependencies. Clone the repository and execute:
  ```bash
  python3 -m http.server 8000
  ```
  or simply open `index.html` directly in any web browser.
- **Technical Accuracy Notice (Educational Embeddings):** The application intentionally utilizes an *illustrative, hand-crafted 8-dimensional semantic lexicon* coupled with deterministic FNV-1a pseudo-random hashing and L2 normalization, rather than an opaque multi-billion-parameter neural embedding model. This deliberate architectural choice ensures immediate, deterministic, and transparent educational exploration without external API keys or heavy weight downloads.
- **Limitations:** Vector representations demonstrate geometric clustering within curated semantic domains (canines, felines, active play, AI concepts) rather than serving as production-grade embeddings for open-domain information retrieval.

---

## Other Portfolio Sections
1. **About Me:** Introduction, academic focus, and quick facts
2. **Technical Skills:** Categorized skills linking to tangible project and open-source evidence
3. **S&AI Open-Source Contributions:** Ten applied-lab pull requests (#76–#85) to `S-AI-Projects/IoT-For-Beginners` with Python standard-library implementations and automated unittest coverage (all open)
4. **Projects:** Exactly 4 featured projects:
   - **Perplexity Explorer:** In-browser NLP application exploring token probabilities and perplexity using Hugging Face Transformers.js and DistilGPT-2
   - **LLM Pipeline Explorer:** Interactive educational app explaining language-model pipeline stages (tokenization, embeddings, cosine similarity, vector visualization)
   - **Mini Google 1998:** Recreation of Google's 1998 PageRank and random surfer algorithm contrasted with keyword frequency ranking
   - **FirstPatch:** Collaborative Hacktoberfest Hack Day 2026 team project (Problem Statement #20) for beginner-friendly issue discovery (Frontend UI, Visual presentation, and Documentation)
5. **Education & Achievements:** B.Tech degree details and Hacktoberfest 2026 Certificate of Achievement (NST ADYPU campus, 24–25 Oct 2026)
6. **Contact:** Direct email link and GitHub profile

## Technologies
- Semantic HTML5
- Responsive modern CSS (CSS Grid, Flexbox, custom properties, WCAG AAA/AA compliant contrast)
- Vanilla JavaScript (Accessible mobile navigation, section scroll spy, collapsible PR cards, subtle reveal transitions)
- Zero external build dependencies

## Project Structure
```
portfolio/
├── index.html
├── README.md
├── assets/
│   ├── certificate/
│   │   ├── hacktoberfest-2026-certificate.pdf
│   │   └── hacktoberfest-2026-certificate-preview.jpg
│   ├── css/
│   │   └── styles.css
│   ├── js/
│   │   └── main.js
│   └── favicon.svg
```

## How to Run Locally
Run a local HTTP server from the repository root:

```bash
# Option 1: Python 3
python3 -m http.server 8000

# Option 2: Node.js (npx)
npx serve .
```

Then open `http://localhost:8000` in your web browser.
