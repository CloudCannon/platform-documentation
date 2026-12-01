# CloudCannon Style Guide — Agent Reference

Machine-readable rules for AI agents and linters. Every rule has a `section` pointing to its full text and examples in `STYLE_GUIDE.mdx`, which is authoritative. When a case is ambiguous, read that section.

**Before writing or editing documentation, read `STYLE_GUIDE.mdx` in full.**

**When you change a rule here,** change the matching section of `STYLE_GUIDE.mdx` in the same change, and update `style_guide_version` and `last_updated` below and the `Version` and `Last Updated` fields in `STYLE_GUIDE.mdx`.

```yaml
style_guide_version: "3.0"
last_updated: "2026-11-06"

principles:
  single_source_of_truth:
    section: "1.2"
    rule: "Each behavior, feature, or screen has one home page. Don't document the same behavior in full on two articles; the other defers with a short summary and a link. Always cross-link related pages."
    applies_to: "articles only; guide pages may restate concepts (7.4.5)"
  tie_breaker:
    section: "0"
    rule: "App behavior wins over this guide and over any page. Between pages, accuracy wins, not recency."
  assumed_app_state:
    section: "1.3"
    rule: "Describe the app with unified configuration on. Never mention the *Use Unified Configuration* checkbox, never restate the assumption in prerequisites, and never report its absence as a finding."
  describe_dont_sell:
    section: "1.4"
    rule: "Describe what a feature does. Never characterize it, and never claim a capability the implementation lacks. Overstatement is a factual error."
  experiential_description:
    section: "1.5"
    applies_to: "details.category: Explanation, and what-is-*.mdx guide pages"
    rule: "Describe what the reader sees and can do, not internal mechanics. Mechanics belong in 'How it works' sections and reference pages."
  write_for_quoting:
    section: "1.6"
    rules:
      - "Each section stands alone: no 'this', 'it', 'as described above', or 'the previous step' pointing into another section"
      - "Prerequisites, plan or permission limits, and irreversibility at the top of the section"
      - "UI text quoted exactly, never paraphrased"
      - "State what the page covers, and what it doesn't where a reader could assume otherwise"
      - "No 'typically' or 'in most cases' on a claim that always holds; otherwise say exactly when it applies"
  section_placement:
    section: "1.7"
    user: "Tasks done in the CloudCannon app"
    developer: "Tasks done in configuration files or a local development environment"
    partner: "Tasks only a Partner Program member can do; link to user/developer articles for ordinary Organization behavior"
    no_shared_titles: "A user/ and a developer/ article never share the same or nearly the same title."
  support_escalation:
    section: "1.8"
    rule: "Send readers to support only where the docs can't solve the problem. Say why support is needed and what to have ready. Never 'contact support' as a general fallback."
  scope:
    section: "0"
    covers: "Articles, guides, glossary, and changelogs in platform-documentation"
    excludes: ["generated configuration reference (configuration-types/STYLE_GUIDE.md)", "CloudCannon app UI text"]

prohibited_words:
  section: "1.4, 5.5"
  words: ["powerful", "seamless", "seamlessly", "effortless", "robust", "intuitive", "blazing-fast", "smart", "simply", "just", "easy", "easily", "obviously", "clearly", "useful", "click here", "read more"]

voice_and_mechanics:
  baseline:
    section: "2.1"
    rules:
      - "Active voice"
      - "Second person ('you')"
      - "Positive instructions, except in warnings"
      - "Plain language, no idioms; dates as YYYY-MM-DD or spelled out"
      - "Gender-neutral language; singular 'they'"
      - "Alt text on every image; never rely on color or position alone"
  we:
    section: "2.2"
    rule: "Use 'you' for the reader's actions. 'We' only in: guides (what the guide covers), introduction-to-*.mdx scaffolding (one or two sentences), a sentence recording a CloudCannon company action, and prescribed phrases ('Before we begin, this article assumes…', 'our support team', 'our [Plan]')."
  tense:
    section: "2.3"
    behavior: "simple present ('Collections appear'), never future"
    step_outcomes: "future ('CloudCannon will open…')"
    steps: "imperative"
    changelogs: "past"
  simple_present_reader_actions:
    section: "2.3"
    rule: "Never describe the reader's actions in simple present in a main clause ('you add', 'you select'). Use can (possible), need to / must (required), present perfect (done), or the imperative (a step)."
    exempt: "Conditional or time clauses where the reader's action triggers what CloudCannon does: 'When you select a file, CloudCannon…', 'If you click the *Save* button…'"
    purpose_clauses: "Rewrite with the infinitive: 'to coordinate updates', not 'while you coordinate updates'."
    also: "Don't chain short simple-present sentences into a sequence; join them, or use a numbered list if the reader does the steps."
    includes: "Relative clauses ('…, which you choose on the *Details* page')."
    incorrect: ["Once it does, you add the *Site* to a *Site Subdomain*.", "You choose the *Site Building Mode* on the *Details* page under *Site Settings*."]
    correct: ["Once it does, you can add the *Site* to a *Site Subdomain*.", "You can change the *Site Building Mode* on the *Details* page under *Site Settings*."]
  referents:
    section: "2.4"
    rule: "Frame solutions as reader actions ('You can fix this by…'), not 'X fixes this'. Never leave 'both', 'this', or 'these' without a clear referent."
  punctuation:
    section: "2.5"
    oxford_comma: true
    list_periods: "complete sentences only"
    em_dash: "sparingly, no spaces"
    double_hyphen_in_prose: false
    contractions: "allowed, except in important notices and other warnings"
    stranded_prepositions: "allowed; rewrite shorter where possible; 'to which' not required"
    em_dash_limit: "At most one per paragraph; prefer a comma, colon, parentheses, or new sentence. Definition lists exempt."
  headings:
    section: "2.6"
    rule: "Sentence case, CloudCannon terms capitalized, no italics, no GlossaryTerm, no skipped levels."
  abbreviations:
    section: "2.7"
    rule: "Spell out on first use with the abbreviation in parentheses. Exempt: API, URL, HTML, CSS. Never 'GIT'."
  numbers:
    section: "2.8"
    rule: "Spell out one to nine; numerals for 10+, measurements, percentages, versions. Never start a sentence with a numeral."
  spelling:
    section: "2.9"
    rule: "US English everywhere except code, keys, paths, quoted external content, and proper nouns."

terminology:
  product_names:
    section: "3.1"
    correct: ["CloudCannon", "GitHub", "GitLab", "Bitbucket", "Eleventy", "Next.js", "SvelteKit", "VS Code"]
    incorrect: ["Cloud Cannon", "cloudcannon", "Github", "Gitlab", "11ty (in prose)"]
  cloudcannon_terms:
    section: "3.2"
    source: "user/glossary/*/*.yml entries with cloudcannon_term: true. List them with: grep -l 'cloudcannon_term: true' user/glossary/*/*.yml"
    form: "As the entry's glossary_term_name spells it, adjusted only for plurals and possessives."
    rule: "Capitalize and italicize in body text, as one span. Keep capitals but drop italics in headings, link text, and alt or other plain-text attributes."
    new_terms: "Create a glossary entry with cloudcannon_term: true. Never add terms to the style guide."
    general_entries: "cloudcannon_term: false entries take a GlossaryTerm on first mention and stay plain after."
    ui_elements: "Italicized under ui_italics whether or not they have an entry (Section Navigation, Trial Countdown, Error Card have none)."
    exception: "Write *Exception*; its entry is named Permission Exceptions."
  never_italicize:
    section: "3.2"
    generic: ["account", "user", "file", "assets", "uploads", "layout", "routing", "markup", "link", "browser", "domain", "email", "URL"]
    acronyms: ["DAM", "SSG", "API", "CDN", "DNS", "HTTP", "CORS", "XSS", "SSO", "SAML"]
    external_services: ["Git", "GitHub", "GitLab", "Bitbucket", "AWS", "Azure", "Make", "Zapier", "Okta"]
    file_formats: ["HTML", "CSS", "JavaScript", "YAML", "JSON", "Markdown", "MDX"]
  preferred_terms:
    section: "3.2"
    replace:
      "repo / git repo / Git repository": "*Git Repository*"
      "source provider / git host / Git provider": "*Git Provider*"
      "config file": "*Configuration File*"
      "kebab menu / three-dot menu / overflow menu": "*Context Menu*"
      "Team Member / team member": "*Organization Member*"
      "Client Sharing": "*Guest Access*"
      "Team page (Org Settings)": "*People* page"
      "Team and Enterprise plans": "*Team or Enterprise Plan*"
      "frontmatter / Front Matter": "front matter"
      "web page / web site": "webpage / website ('static site' and 'static site generator' are fine)"
      "e-mail": "email"
      "login (verb)": "log in / sign in"
      "drop-down / check box / dialog / popup / popover": "dropdown / checkbox / modal"
      "file name": "filename"
      "unsecure": "insecure"
  term_vs_ordinary_word:
    section: "3.3"
    rule: "Italicize when the word names the CloudCannon thing; plain when it carries its ordinary meaning."
    plain_examples:
      Permission: "you have permission to publish"
      Scope: "out of scope"
      Exception: "with the exception of"
      Subdomain: "subdomains you haven't configured (DNS sense)"
      Access Review: "run an access review each quarter (the activity)"
      Free Trial: "how long the trial lasts (a period)"
      Health Check: "your client health (a condition)"
      Members: "add members to a *Permission Group* (relational); test: does 'Organization Members' fit?"
      Hosting Bandwidth / Build Time: "purchase additional bandwidth (a quantity)"
    scope_values: "*Project*, *Site*, *Group*, *Base Domain* italic; Global plain. A value and *Scope* are two spans: a *Site* *Scope*. Italicize *Permission* only where it names an object in the app."
    always_italic_no_plain_form: ["Seat", "Add-On", "Overage"]
    seat: "Names capacity, never a person. 'Inviting an *Organization Member* uses a *Seat*'; never 'invite a *Seat*', never capacity as a member count."
    ui_labels_verbatim: ["Add subdomain", "Bandwidth", "Health", "Danger", "Warning", "Informational", "Passed"]
  unlabeled_containers:
    section: "3.4"
    rule: "Containers such as *Filter Bar*, *Card*, and *App Sidebar* are terms though the app shows no label. Don't call a term invented because it isn't in app source; verify against existing docs."
  plans:
    section: "3.5"
    documentable: ["Standard", "Team", "Enterprise", "Lite"]
    never_name: ["Pro", "Business", "Developer", "Agency", "Free", "Personal"]
    scope: "Plan names only. *Free Trial* and the *Developers* group are unaffected. Don't derive the set from plan_details.yml flags."
    form: "*Standard Plan*, *Team Plan*, *Enterprise Plan*, *Lite Plan*, *Subscription Plan*. Never bare 'plan' or 'Plan': a tier name or 'Subscription' must precede it."
    glossary_link: "First mention of *Subscription Plan* and of each tier links its glossary entry (s/subscription-plan.yml, l/lite-plan.yml, s/standard-plan.yml, t/team-plan.yml, e/enterprise-plan.yml)."
    ui_labels_verbatim: true
  release_stages:
    section: "3.6"
    names: ["Internal Beta", "Private Beta", "Public Beta"]
    form: "Both words capitalized, no italics. Never 'Open Beta', 'closed beta', or bare 'beta'."
    internal_beta: "Never documented, announced, or named."
    private_beta: "Documented in beta/ with the Private Beta notice; not in the changelog."
    public_beta: "Documented with the Public Beta notice; announced in the changelog as Public Beta."
  vague_stand_ins:
    section: "3.7"
    editor: "Only directly after an interface name (*Visual Editor*, code editor, rich text editor). Never a person. Allowed compounds: Visual Editor API, inEditorMode, editor-only."
    the_interface: "Never. Name the surface or write 'in CloudCannon'."
    switcher: "Never for a named element (the Organization or client control is the *Context Menu*). 'Locale switcher' is correct."
  who_can_do_something:
    section: "3.9"
    rule: "In body prose, describe capability by permission, not role: 'If your *Permission Group* has the `X` permission, you can…'. Where a control needs a permission, say what to do when it's missing. Name a plan only after confirming the feature flag."
  permission_group_names_in_prose:
    section: "3.8"
    rule: "One italic span with the app's group name: *Owners Permission Group*, *Partner Permission Group*. Never *Owner Permission Group* or *Owners* *Permission Group*. Add 'Default' only when contrasting with custom groups."

describing_the_ui:
  navigation_nouns:
    section: "4.1"
    pages: "App Sidebar destinations, Site Navigation destinations, and Org Settings destinations (Details, Branding, People, Subscription)"
    tabs: "People page: Members, Groups, Guests (Guests needs org:settings:details:read). Project page: Publishing, Project Settings"
    sections: "Project Settings destinations: Details, Repository, Branch Defaults, Deploy Previews"
    rule: "Choose the noun by location, not label. Capitalize the name, lowercase the level."
  ui_italics:
    section: "4.2"
    rule: "Italicize every UI element name in body text, matching the app's label. Italicize the name, not a following descriptor ('the *Project* page'). Possessive inside italics (*Site's*). Italicize external service field names (*AllowedOrigins*)."
    no_italics_in: ["headings", "link text", "alt and other plain-text attributes"]
    ordinary_word_labels: "A label that is also an ordinary word (Save, Publish, Delete) is italic only when it names the control: 'Click the *Save* button', but 'save your changes'."
    never_italics_for: ["emphasis", "code", "file names", "paths"]
  control_type:
    section: "4.3"
    rule: "Name the control type after the label (button, link, icon, tab, dropdown, option, menu item, field, checkbox, toggle): 'Click the *Apply Coupon* button'. Never bare 'Click *X*'."
    variable_labels: "Bracket the variable inside the italics: *Delete [Project Name]*, *Select [Plan Name]*. Never quote only the fixed part, or one variant."
  navigation_flow:
    section: "4.4"
    order: ["App Sidebar", "item in the browser", "sub-item", "modal or section"]
  arrows:
    section: "4.5"
    rule: "No arrow characters in prose."

formatting_and_links:
  bold:
    section: "5.1"
    allowed: ["Notice headings", "the term in a list of definitions, followed by an em dash"]
    never: ["UI elements", "inline definitions", "emphasis"]
  emoji:
    section: "5.2"
    allowed: "One per page, only in the welcome on a guide's index.mdx or the congratulations on more-resources.mdx."
  inline_code:
    section: "5.3"
    use_for: ["file names", "paths", "configuration keys", "values", "HTML elements", "CSS classes", "commands"]
    method_references: "Body prose: `*.method()`; where methods on different objects sit side by side, name each object. Code blocks and their annotations: the code's own variable (`api.files()`, `file.claimLock()`)."
  link_paths:
    section: "5.4"
    internal: "Markdown link with the full /documentation/ path (user-articles, developer-articles, partner-articles, user-guides, developer-guides, developer-reference, changelog)."
    other_cloudcannon_pages: "HTML anchor with the full https://cloudcannon.com/ URL, same tab. Never root-relative (/pricing/ breaks)."
    protocol_relative: "never"
  link_text:
    section: "5.5"
    cross_link_frame: "please read our documentation on [link]"
    rule: "In the frame, link text is a lowercase rephrase of the target title, never the title verbatim. Choose by grammatical shape, not category; term-named articles are still rephrased."
    rephrase:
      imperative_title: "gerund: Rename your Organization -> [renaming your Organization]"
      what_title: "What are Branch Defaults? -> [what Branch Defaults are]"
      how_title: "How does billing work in the Partner Program? -> [how billing works in the Partner Program]"
      why_title: "Why update from a Publish Branch? -> [why to update from a Publish Branch]"
      best_practice_title: "Best practices for Custom Permission Groups -> [best practices for Custom Permission Groups]"
      noun_title: "a reference page or other noun title -> a descriptive noun phrase ([the permissions reference])"
    inline_noun_link: "Where the link is the noun the sentence needs, link the term itself, capitalized."
    action_link: "Where a sentence names the reader's action and another article has the steps, link the action as phrased, lowercase, long enough to say what is there."
    no_related_articles_section: true
  external_links:
    section: "5.6"
    third_party: '<a href="…" target="_blank" rel="noopener noreferrer">'
    cloudcannon_owned_new_tab: '<a href="…" target="_blank" rel="noopener">'
    never: "Markdown syntax for external links"
  renaming:
    section: "5.7"
    filename_matches_title: "Filename is the slugified details.title (changelogs excepted). Rename the file with the title and update links and related_articles."
    redirect: "A page that was live on main needs a 301 in .cloudcannon/routing.json when renamed, moved, or removed. Chain older redirects so every path is one hop."
    never_on_main: "No redirect needed; repoint links and delete the file."
    no_stub_articles: true

components:
  notice:
    section: "6.1"
    wording_carries_meaning: "info_type is absent from the Markdown export and search; the text alone must say what kind of notice it is."
    types:
      deprecated: "top of article"
      pricing: "top of article"
      permissions: "top of article"
      important: "top if it applies to the whole article, otherwise beside its section"
      info: "beside the content, never first"
    order: ["deprecated", "pricing", "permissions", "important"]
    destructive_actions: "Always an important notice at the top stating what is lost, after the permissions notice"
    never_in_sections: ["pricing", "permissions"]
    no_inherited_gates: "Don't repeat a parent feature's gate in a sub-feature article."
    permissions:
      section: "6.1.3"
      heading: "**Permissions required**"
      length: "One or two sentences. Name all permissions in one clause; per-action detail goes at the top of that action's section. Leave out permissions only some actions need."
      group_names: "Italicized in the notice."
      partner: "Name *Partner* alongside *Owners*; keep 'Default' in the link text. Don't explain Client Organizations in the notice."
      no_permission_string: "Add '[Custom Permission Groups](…) cannot be granted this permission.' Verify against the registry first."
      form: "Members of the *[Group]* [and *[Group]*] [Default Permission Groups](/documentation/user-articles/what-are-default-permission-groups/), or [Custom Permission Groups](/documentation/developer-articles/what-are-custom-permission-groups/) with the `[permission]` permission, can [action]."
      owner_gated_form: "Members of the *Owners* and *Partner* [Default Permission Groups](/documentation/user-articles/what-are-default-permission-groups/) can [action]."
    pricing:
      section: "6.1.4"
      heading: "**Subscription Plan required**"
      sentence: "Plain, not bold: '[Feature] is available on our <a href=\"https://cloudcannon.com/pricing/\">[Plans]</a>.' Name the gated feature; one sentence per gate."
      never: ["vague 'Some features…'", "a single bold sentence with no heading", "Markdown link to pricing"]
    other_gates:
      section: "6.1.5"
      private_beta: "pricing type, heading '**This feature is available through a Private Beta.**', route to support"
      public_beta: "important type, heading '**This feature is in Public Beta.**', 'available to everyone, but is still in development, so CloudCannon may change it'"
    deprecated:
      section: "6.1.6"
      parts: ["bold status naming the feature", "maintained, critical bugs fixed, no further development; 'Existing *Sites* relying on this configuration will keep working'; date where known", "replacement with link, or say there is none"]
      never: ["CloudCannon cannot guarantee support", "Existing configurations keep working"]
  code_blocks:
    section: "6.2"
    no_plain_fences: true
    multicodeblock:
      use_for: "CloudCannon configuration (YAML/JSON toggle); markers ___N___"
      required_attributes: ["language", "translate_into", "source"]
    annotation:
      rules: ["Number from 1, sequentially", "Each number matches a marker in the block it closes", "Placed after the closing fence, inside the component's closing tag", "One or two sentences, tied to the marked line; the explanation is also in prose before the block", "Surround annotation text with blank lines when it contains Markdown"]
    codeblock:
      use_for: "single-format file contents; markers are comments in the block's language: <!--N--> HTML, /*N*/ JS/TS/Astro/CSS, #N Shell/Python/Ruby; end of a complete line, never inside attributes"
      required_attributes: ["language (never empty)", "source"]
    prose_first: "Explain what the code does in prose before the block; annotations only tie a number to a line, in one or two sentences."
    annotation_markdown: "Surround annotation text with blank lines when it contains Markdown."
  docshot:
    section: "6.3"
    required_attributes: ["docshot_key", "alt", "title", "type"]
    alt_form: "A screenshot of [page or element] shows [what it shows]."
    type: ["screenshot", "ui-snippet"]
    needed_when: ["locating something whose position isn't obvious", "walking through a screen or flow", "describing what something displays"]
    not_needed: ["a single named control in a step", "concept pages without UI", "configuration and code reference"]
    missing: "Place a [docshot] placeholder and set author_notes.docshots to Needs docshots."
    no_near_duplicates: "Don't add a DocShot that differs from a sibling only by a transient indicator."
  docsimage:
    section: "6.4"
    required_attributes: ["path", "alt", "title", "type"]
    use_for: ["illustrations", "screenshots not of the CloudCannon app"]
  mermaid:
    section: "6.5"
    required_attributes: ["chart", "alt"]
    optional_attributes: ["caption"]
    use_for: ["flowcharts", "sequence diagrams", "state machines", "decision trees"]
  glossaryterm:
    section: "6.6"
    required_attributes: ["term (path to the glossary .yml)"]
    rule: "First mention in body prose of a term with a user/glossary/ entry. Never in headings, on linked text, or for terms without an entry."
  optionstable:
    section: "6.7"
    use_for: "hand-written options not in the CloudCannon schema"
    required_attributes: ["label (each OptionsRow)", "type_markdown (each OptionsRow)"]
    optional_attributes: ["required (each OptionsRow)"]
    no_markdown_tables: true
  referencedatatable:
    section: "6.8"
    required_attributes: ["section (each ReferenceDataRow)", "ref_key (each ReferenceDataRow)"]
    optional_attributes: ["display_label"]
    sections: ["type.Configuration", "type.Routing", "type.InitialSiteSettings"]
    rules: ["rows alphabetical by rendered label", "no deprecated keys", "list the parent where a page documents its children", "set display_label where the two-segment label loses context", "don't mix with OptionsRow"]

page_types:
  shared:
    section: "7.1"
    category: ["Explanation", "Instructions", "Reference"]
    description: "One sentence, about 125 characters, never a colon."
    related_articles: "optional, max 3; _type in user_articles, developer_articles, partner_articles, user_guides, developer_guides, partner_guides; one page per guide"
    docshots_values:
      "Added!": "every needed DocShot present"
      "Needs docshots": "at least one needed DocShot missing"
      "Not applicable": "no app screenshots needed; never when one is missing"
    closing: "Inline links, never a '## Related articles' section."
    prerequisites: "Before we begin, this article assumes…"
  explanation:
    section: "7.2"
    required_front_matter: ["_schema: default", "_uuid", "_created_at", "details.title", "details.description", "details.image", "details.category: [Explanation]", "details.related_articles (optional, max 3)", "author_notes.docshots"]
    titles: ["What is a/an X?", "What are X?", "How do/does X…? (with question mark)", "Why…?", "Best practice(s) for…", "Introduction to…"]
    concept_opening: "A one- or two-sentence definition, never a lead-in."
    mechanism_opening: "Answer the title question in the first one to three sentences."
    section_introduction: "Topic and link order must match _data/navigation/*.yml; link only within the section."
  instructions:
    section: "7.3"
    required_front_matter: ["_schema: default", "_uuid", "_created_at", "details.title", "details.description", "details.image", "details.category: [Instructions]", "details.related_articles (optional, max 3)", "author_notes.docshots"]
    titles: "Imperative ('Add a file', 'How to [action]' without a question mark). Never gerunds."
    steps:
      - "Lead-in sentence ending in a colon before every list"
      - "One action per step, imperative verb (Click, Select, Enter, Open, Navigate, Type, Upload, Choose); never 'Go to'; vary verbs across consecutive steps"
      - "No explanations inside steps"
      - "Assume earlier steps are complete; no caveats about what an earlier step enables"
      - "Every step that opens or changes a screen states its result, in the future tense, in the same step"
      - "Outcome sentence directly after the last step; DocShots after it"
      - "No blocks between steps of one list; a block after the final step with no further steps is fine"
  guide:
    section: "7.4"
    required_front_matter: ["_schema: default", "_uuid", "_created_at", "details.title", "details.order", "details.image", "details.description", "details.start_nav_group (null or group heading)", "details.related_articles: null", "author_notes.docshots"]
    data_yml_required: ["_schema: guide_data", "guide_title", "guide_summary", "guide_icon", "guide_icon_invert_for_dark_mode", "initial_section_heading"]
    data_yml_schema: "guide_data"
    developer_guides_register_in: "developer/guides/index.mdx (combined_guides.yml is user guides only)"
    front_matter: "order and start_nav_group required, no category, related_articles null, description ~125 characters with no colons"
    index: "Title 'Introduction', order 1; welcome, overview, prerequisites ('Before we begin, this guide assumes…')"
    pages: "Prose instructions, never numbered lists. 'Will' for the result of an action the page just described; present for general behavior. Forward references inline. End with an unlinked 'In the next step of this guide, we'll…' sentence (not on index or more-resources). No closing linked CTA."
    self_contained: "May restate article concepts; GlossaryTerm on first mention per page; assumptions in index prerequisites; links offer depth, never something needed to continue."
    more_resources: ["one-sentence congratulations", "support sentence with support team and CloudCannon Community links", "## headings named by next action", "intro sentence before each list", "'[Link] — one sentence' entries"]
  glossary:
    section: "7.5"
    required_front_matter: ["_schema: default", "glossary_term_name", "term_description", "documentation_link (may be empty)", "cloudcannon_term"]
    path: "user/glossary/[letter]/[term-name].yml"
    fields: ["_schema: default", "glossary_term_name", "term_description", "documentation_link", "cloudcannon_term"]
    cloudcannon_term: "true for a CloudCannon feature, concept, or UI element; false for a general concept, external product, or release stage."
    opening: "A noun phrase that defines the term without repeating it ('A group of related files…'). Never 'X is…' or 'This is…'."
    length: "Two or three sentences, under 100 words; one for simple terms, four or more for complex features."
    abbreviation_opening: "An abbreviation of [Full Term]."
    documentation_link: "Full /documentation/ path or full URL; prefer explanation articles; empty for generic terms; never a changelog."
  changelog:
    section: "7.6"
    required_front_matter: ["_schema: default", "title", "date (ISO 8601, +13:00 in NZDT, +12:00 otherwise)"]
    scope: "Shipped to all users. Exclude Internal Beta, Private Beta, and unreleased work."
    filename: "changelogs/YYYY/MM-DD_slug.mdx; fixes-only releases use general-fixes"
    front_matter: "_schema: default, title (sentence case), date (ISO 8601, +13:00 in NZDT, +12:00 otherwise)"
    sections: ["Features & Improvements", "Fixes"]
    grouping: "Large releases group Features & Improvements under ### themes ordered UI, setup, administration, ending '### Other improvements'. Never group Fixes."
    verbs: ["Added", "Changed", "Improved", "Removed", "Fixed"]
    entry: "Past-tense verb, 'allowing you to…' clause saying what the reader gains, documentation link. Mechanics in present-tense sub-bullets. Never instructions or 'You can now…'."
    reasons: "Renames, moves, and changed defaults state why. A new option beside a working one says the existing one is unchanged."
    permissions: "Only when the permission gates a whole page or area."
    dependency_updates: "Updated dependencies to patch security vulnerabilities."
  api_changelog:
    section: "7.7"
    required_front_matter: ["_schema: default", "title (names the change)", "date (same as the main changelog entry)"]
    location: "developer/reference/api/changelog/YYYY/MM-DD_slug.mdx"
    main_changelog_sentence: "Updated the CloudCannon API, which is in Public Beta. For more information, please read our [API changelog](/documentation/developer-reference/api/changelog/)."
    sections: ["Added", "Changed", "Deprecated", "Removed", "Fixes"]
    endpoints: "In code with method and full path."

validation:
  check_for:
    - "markdown pipe tables in documentation pages"
    - "markdown syntax for external or pricing links"
    - "plain code fences"
    - "prohibited words"
    - "British spellings"
    - "bare 'plan' / 'Plan' without a tier or 'Subscription'"
    - "deprecated plan names"
    - "non-italicized CloudCannon terms or UI elements in body text"
    - "italics in headings, link text, or alt attributes"
    - "bare 'Click *X*' without a control type"
    - "partial quote of a variable control label"
    - "bold outside notice headings and definition lists"
    - "simple present for the reader's actions in a main clause"
    - "'editor' as a person or without an interface name; 'the interface'; 'switcher' for a named element"
    - "wrong navigation noun (page, tab, section)"
    - "cross-link text quoting the target title verbatim"
    - "'## Related articles' section"
    - "backward references across sections ('as described above', 'the previous step')"
    - "capability described by role instead of permission"
    - "generic 'contact support' with no reason or details to have ready"
    - "permissions notice over two sentences, or missing *Partner* on an owner-gated action"
    - "pricing notice without the 'Subscription Plan required' heading"
    - "instructions: missing lead-in, explanations in steps, repeated verbs, blocks between steps, missing outcome sentence, DocShot before the outcome sentence"
    - "guide pages: numbered lists, closing linked CTA, related_articles not null"
    - "changelogs: present tense, 'You can now…', missing reason"
  ignore:
    - "Passive voice in technical descriptions"
    - "Missing periods in list fragments"
    - "A block after the final step of a complete list with no further steps"
    - "'When you…' / 'If you…' clauses in simple present"
    - "Sentences ending in a preposition"
```
