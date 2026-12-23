# CloudCannon Style Guide — Agent Reference

Machine-readable style rules for AI agents and automated linters. These rules are a companion to the human-readable guide at `STYLE_GUIDE.mdx`, which contains the full prose explanations, examples, and rationale behind every rule. When rules conflict or a case is ambiguous, `STYLE_GUIDE.mdx` is authoritative.

**Before writing or editing any documentation, read `STYLE_GUIDE.mdx` in full.**

**For agents making updates to this file:** Also update the corresponding section in `STYLE_GUIDE.mdx` with the prose explanation and examples. Update the revision history in both files: `last_updated` and `style_guide_version` in the YAML block below, and the `Last Updated` and `Version` fields and the revision history table (Section 4) in `STYLE_GUIDE.mdx`.

```yaml
style_guide_version: "2.118"
last_updated: "2026-12-23"

documentation_architecture:
  single_source_of_truth:
    prefer: "Specific, single-purpose pages. Split by discrete topic or distinct reading context (e.g. opt-in/configurable behavior vs default behavior). Splitting for specificity is good."
    one_home: "Each behavior, feature, or screen has one home page. A general page may summarize a topic in a short paragraph and link to the specific page that covers it thoroughly — intended pattern, not duplication."
    similarity_ok: "Similar content across pages covering DIFFERENT topics is accurate, not duplication (e.g. Snippets pages, where each snippet type behaves similarly but has its own home)."
    avoid: "The SAME behavior or appearance documented in full on two pages, even when both are accurate — dilutes search and will drift. Consolidate to one authoritative page; others defer with a short summary and a link."
    scope: "This rule governs ARTICLES, which compete with one another in search. It does NOT govern guide pages — see guides_exception and documentation_types.guide.self_contained_context."
    guides_exception: "A guide page carries a reader through a task, so it MAY fully restate a concept an article already owns rather than linking out for the definition. Deliberate duplication, conditional on glossary terms on first mention and assumptions stated in the guide's index.mdx. Mirrors STYLE_GUIDE.mdx §2.4.6a."
    always_cross_link: true
    tie_breaker: "When pages disagree, accuracy wins, not recency. App behavior and STYLE_GUIDE.mdx are the ultimate tie-breakers; fix toward them."
  assumed_app_state:
    unified_configuration: "The documentation assumes every Organization uses unified configuration. Describe the app with unified configuration on; do not mention the *Use Unified Configuration* checkbox or UI that appears only without it. Docs-wide, so do not restate it in a guide's index.mdx prerequisites or an article's 'Before we begin' sentence, and do not report its absence as a review finding. Mirrors STYLE_GUIDE.mdx §1.7.2."

terminology:
  disambiguation:
    editor:
      rule: "Use 'editor' only for an editing interface, and only when immediately preceded by the name of that interface. Never use 'editor' to mean a person."
      for_interfaces:
        - "Visual Editor, Content Editor, Data Editor, Source Editor (UI names per italics rules)"
        - "code editor, IDE, or named product (e.g. VS Code) for where developers write code"
        - "rich text editor, WYSIWYG editor, or name the host UI"
      for_people: "Use a specific role term: Organization Member, translator, content author. Never 'editor' or 'editors'."
      compounds_allowed_when_context_clear:
        - "Visual Editor API"
        - "inEditorMode"
        - "editor-only (preview vs live Site when sentence names the environment)"
    interface:
      rule: "Never use 'the interface' as a stand-in for a part of CloudCannon. Name the surface — the Visual Editor, the Data Editor, the App Sidebar, a page — or rephrase to 'in CloudCannon'. A reader cannot act on 'the interface', and the phrase carries no extractable fact when a passage is quoted out of context. Same family as the editor rule above. Mirrors STYLE_GUIDE.mdx §1.3.3."
      correct:
        - "Editor Links let you link to other pages in CloudCannon."
        - "…resolved by CloudCannon in the *Data Editor* following your update."
      incorrect:
        - "Editor Links let you link to other sections of the interface."
        - "A visual representation of a file in CloudCannon's interface."
      exception: "'Interface' is acceptable as the noun in a definition of a named surface, because the name being defined is the surface and the rest of the phrase says what it is for. Glossary entries for a Browser open with \"CloudCannon's interface for…\"; inputs and editors are defined as \"an editing interface for…\"."
      exception_correct:
        - "*Sites Browser*: CloudCannon's interface for managing and organizing all the *Sites* within an *Organization*."
        - "A Text input is an editing interface for plain text content."
    switcher:
      rule: "Do not use 'switcher' as the name of a CloudCannon UI element that already has one. The control that moves between Organizations or clients is the *Context Menu*, headed *Switch Organization* or, inside a Partner Organization, *Switch Client*. Mirrors STYLE_GUIDE.mdx §1.3.3."
      not_a_blanket_ban: "'Locale switcher' is the name of the floating control the Rosey CloudCannon Connector adds to the Visual Editor; it has no other name and stays. docshot_key values are filenames, not prose, and are unaffected."
      correct:
        - "Open the *Context Menu* on the *Organization* *Card*."
        - "a floating locale switcher appears in the corner of the preview"
      incorrect:
        - "Open the Organization switcher."
    offers:
      rule: "When something is available because of configuration, say it is configured. Do not say an editor, input, or toolbar 'offers' it. 'Offers' reads as though CloudCannon decides what appears, and hides that a configuration key controls it. Keep 'offers' for options no configuration controls. Mirrors STYLE_GUIDE.mdx §1.3.6."
      correct:
        - "…pasting content into a rich text editor configured with code blocks but not snippets…"
      incorrect:
        - "…pasting content into a rich text editor that offers code blocks but not snippets…"
  settings_navigation_hierarchy:
    rule: "Name a settings destination by its location, not its label — the same label can be a page in one area and a section in another. Verify location before choosing the noun."
    org_settings: "Org Settings contains PAGES (Details, Branding, People, Subscription, etc.). Refer to each as a 'page': 'the Details page under Org Settings'. Never call an Org Settings destination a 'section'."
    people_page: "The People page (a page under Org Settings, formerly the Team page) contains TABS: Members, Groups, and Guests. The Guests tab appears only with the org:settings:details:read permission. Refer to these as 'tabs': 'the Members tab'. Members, Groups, and Guests are not pages."
    project_settings: "The Project Settings tab (in the Project view) contains SECTIONS (Details, Repository, Branch Defaults, Deploy Previews, etc.). Refer to each as a 'section': 'the Repository section'."
    collision_note: "Details exists in both Org Settings (a page) and Project Settings (a section) — the correct noun depends on which area the doc is describing."
    correct:
      - "Navigate to the *Details* page under *Org Settings*."
      - "Open the *Members* tab on the *People* page."
      - "In the *Project Settings* tab, open the *Repository* section."
    incorrect:
      - "Navigate to the *Details* section in *Org Settings*."  # it is a page, not a section
      - "Open the *Members* page."  # Members is a tab on the People page

  navigation_hierarchy:
    rule: "Outside the settings areas above, name each level of nesting by what it is. Page: a top-level destination (the Project page, the Site Dashboard, the Sites Browser). Tab: a sub-area of a page in horizontal navigation within it (the Publishing tab on the Project page). Section: a sub-area of a tab in side navigation within it (the Deploy Previews section of the Project Settings tab). Capitalize and italicize the label; keep the level noun lowercase. Mirrors STYLE_GUIDE.mdx §1.7.1."
    navigation_surfaces: "The App Sidebar links to top-level pages (Home, Sites, Projects, Domains, Org Settings). The Site Navigation lists pages within a Site. The Section Navigation lists the sections of a tab."
    correct:
      - "From the *Project Settings* tab, select the *Deploy Previews* section."
      - "Select *Deploy Previews* from the *Section Navigation*."
    incorrect:
      - "From the Project Settings page, select the Deploy Previews tab."  # Project Settings is a tab; Deploy Previews is a section

  plan_capitalization:
    rule: "Plan names are capitalized AND italicized. The product noun 'Plan' must never appear bare — a tier name or the word 'Subscription' must immediately precede it every time. Write '*[Tier] Plan*' (*Standard Plan*, *Team Plan*, *Enterprise Plan*, *Lite Plan*) or '*Subscription Plan*' (plural *Subscription Plans*). Rephrase every former head-noun, state-descriptor, and attributive use to carry 'Subscription'."
    italicize_and_capitalize:
      - "Named tiers: *Standard Plan*, *Team Plan*, *Enterprise Plan*, *Lite Plan*"
      - "Generic product noun: *Subscription Plan*, *Subscription Plans*"
    never_bare_plan:
      rule: "'Plan' as the product noun never stands with only an article, possessive, or adjective in front of it, and never modifies another noun on its own. Rephrase so a tier name or 'Subscription' immediately precedes 'Plan'."
      rewrites:
        - "your plan / the plan / each plan -> *your Subscription Plan* / *the Subscription Plan* / *each Subscription Plan*"
        - "change plans / a range of plans -> *change Subscription Plans* / *a range of Subscription Plans*"
        - "current plan / paid plan / new plan / legacy plan -> *current Subscription Plan* / *paid Subscription Plan* / *new Subscription Plan* / *legacy Subscription Plan*"
        - "plan pricing / plan limits / plan changes / plan details -> *Subscription Plan* pricing / *Subscription Plan* limits / *Subscription Plan* changes / *Subscription Plan* details"
    glossary_link:
      rule: "*Subscription Plan* takes a glossary link on first mention (comp.GlossaryTerm, term /user/glossary/s/subscription-plan.yml, glossary_term_name 'Subscription Plan'); subsequent mentions are italicized with no link. Each named tier also takes a glossary link on its first mention, using its own entry (l/lite-plan.yml, s/standard-plan.yml, t/team-plan.yml, e/enterprise-plan.yml); link each tier separately."
    documentable_plans:
      rule: "Only four plans may be named in documentation: Standard, Team, Enterprise, Lite. Never name Pro, Business, Developer, Agency, Free, or Personal — not in article bodies, plan-tier notices, glossary descriptions, or plan-comparison statements — even when a feature flag in `app` enumerates them."
      allowed: ["Standard", "Team", "Enterprise", "Lite"]
      never: ["Pro", "Business", "Developer", "Agency", "Free", "Personal"]
      scope: "This rule governs PLAN NAMES only. It does not touch other terms that happen to contain these words — *Free Trial* is a separate CloudCannon feature and stays; so does the *Developers* Permission Group, which is unrelated to the deprecated Developer plan. Only suppress the word when it names a Subscription Plan tier."
      why:
        - "Pro, Business, Developer and Agency are deprecated and no longer offered."
        - "Personal is the database default every Organization starts on (`organisations.plan` defaults to `cc_personal`), so it is a starting state rather than a tier anyone selects."
        - "There is no `free` plan entry in the app at all."
      verifying_gating:
        rule: "Gating is expressed as feature flags rather than plan names (`has_feature?('custom-permissions')`, not a check for 'Team'). Confirm the flag first, then work out which plans carry it. Do not derive the allowed list from `plan_details.yml` flags — Lite is marked `visible: false` alongside Personal, so neither `visible: true` nor `legacy: false` selects the right set."
        lives_in: ["config/user_config/plan_details.yml", "config/user_config/feature_categories.yml", "app/models/concerns/organisation_extensions/billing.rb"]
      no_gate_to_document:
        rule: "When a feature is available on every documentable plan, there is no tier gate — do not invent one, and leave generic 'change to a Subscription Plan that includes X' wording alone."
    ui_labels_exempt:
      rule: "UI labels match the app verbatim, regardless of this rule (reproduce exact casing)."
      capitalized_in_app: ["Review your Subscription Plan (button)", "Update your Subscription Plan (page)", "Your Subscription Plan (page)", "Plan resources (label)"]
    correct:
      - "Your trial starts on the *Standard Plan*."
      - "You can upgrade your *Subscription Plan* at any time."
      - "If your usage is above your new *Subscription Plan's* limits, resolve the flagged resources."
    incorrect:
      - "Your trial starts on the Standard plan."              # tier name not capitalized or italicized
      - "You can upgrade your Plan at any time."               # bare product noun; write *Subscription Plan*
      - "You can upgrade your subscription plan at any time."  # lowercase and not italicized
      - "Compare plan pricing."                                # attributive bare 'plan'; write *Subscription Plan* pricing

  required_terms:
    product_name: "CloudCannon"
    git_providers:
      - "GitHub"
      - "GitLab"
      - "Bitbucket"
    static_site_generators:
      - "Jekyll"
      - "Hugo"
      - "Eleventy"
      - "Astro"
      - "Next.js"
      - "Gatsby"
      - "SvelteKit"
      - "Nuxt"
  
  capitalized_concepts:
    # Every term in italicization_rules.use_asterisks_for is also capitalized; this list mirrors STYLE_GUIDE.mdx §1.2.2.
    - "Site"
    - "Organization"
    - "Project"
    - "Collection"
    - "Organization Member"
    - "Permission Group"
    - "Permission"
    - "Scope"
    - "Exception"
    - "Resource"
    - "Base Domain"
    - "Subdomain"  # the CloudCannon object on a Custom Domain; generic DNS sense stays lowercase (see subdomain_vs_dns_subdomain)
    - "Redirect Subdomain"
    - "Site Subdomain"
    - "Fallback Redirect"
    - "SSL Certificate"  # also *Custom SSL Certificate*; modifiers stay lowercase (a wildcard *SSL Certificate*)
    - "DNS Provider"
    - "Schema"
    - "Structure"
    - "Configuration File"
    - "Dataset"
    - "Visual Editor"
    - "Content Editor"
    - "Data Editor"
    - "Source Editor"
    - "Data Panel"
    - "API Object"  # the Visual Editor API object from useVersion(); generic plural "API objects" stays lowercase
    - "Collection Browser"
    - "File Browser"
    - "Asset Browser"  # the page each link under the Assets heading in the Site Navigation opens, one per assets_config entry
    - "Sites Browser"
    - "Organizations Browser"
    - "Filter Bar"
    - "Card"
    - "Error Card"
    - "Context Menu"
    - "Site Navigation"
    - "Section Navigation"
    - "Site Header"
    - "App Sidebar"
    - "Trial Countdown"
    - "Git Provider"
    - "Git Repository"
    - "Pull Request"
    - "Access Review"
    - "Seat"
    - "Health Check"
    - "Visual Data Previews"  # deprecated v0 Visual Editor API feature; still a CloudCannon concept, so capitalized and italicized
    - "Visual Data Bindings"  # deprecated data-cms-bind feature; capitalized and italicized as above
  
  preferred_terms:
    "Git Repository": ["repo", "git repo", "Git repository", "repository (when Git context is clear)"]
    "Git Provider": ["source provider", "git host", "Git provider"]
    "Site files": ["source files (unless specifically referring to source code)"]
    "Configuration File": ["config file", "configuration (meaning the file)"]
    "front matter": ["frontmatter", "Front Matter"]
    "webpage": ["web page"]
    "website": ["web site", "site (when ambiguous with CloudCannon Site)"]
    "email": ["e-mail"]
    "sign in": ["login (as verb)"]
    "log in": ["login (as verb)"]
    "dropdown": ["drop-down", "drop down"]
    "checkbox": ["check box"]
    "modal": ["dialog", "popup", "popover"]
    "filename": ["file name"]
    "insecure": ["unsecure"]
    "Context Menu": ["kebab menu", "three-dot menu", "three dot menu", "overflow menu"]
    "Team or Enterprise Plan": ["Team and Enterprise plans", "Team or Enterprise plan"]
    "Organization Member": ["Team Member", "team member"]  # the app renamed the term
    "Guest Access": ["Client Sharing"]  # the app renamed the feature
    "People page": ["Team page"]  # the Org Settings page the app renamed

  release_stages:
    rule: "Name release stages with both words capitalized and no italics. Never 'Open Beta', 'closed beta', or 'beta' on its own for a stage. Mirrors STYLE_GUIDE.mdx §1.3.5."
    internal_beta: "Internal Beta: CloudCannon staff only. Never documented, announced in a changelog, or named where readers can see it. No glossary entry."
    private_beta: "Private Beta: customers on request. Documented in the beta/ section with the Private Beta pricing notice. Not announced in the main changelog."
    public_beta: "Public Beta: everyone, but still in development, so CloudCannon may change it. Documented in the main docs with the Public Beta important notice, and announced in the changelog, saying it is in Public Beta."
    glossary: "Private Beta and Public Beta have glossary entries linking to /documentation/beta/."

prohibited_phrases:
  - "click here"
  - "read more"
  - "simply"
  - "just"
  - "easy"
  - "easily"
  - "obviously"
  - "clearly"
  - "powerful"
  - "seamless"
  - "seamlessly"
  - "effortless"
  - "robust"
  - "intuitive"

voice_and_tense:
  voice: "active"
  person: "second"
  tense:
    always_true_or_current_state: "present"
    consequences: "future"  # of a reader action, a condition being met, or a scheduled event
    inside_until_when_if_after_before: "present"
    instruction_steps: "imperative"
    changelogs_and_troubleshooting_history: "past"
    correct:
      - "Collections appear in the *Site Navigation*."
      - "When usage reaches 100%, CloudCannon will lock builds for your *Organization*."
      - "Builds will stay locked until the allowance resets."
    incorrect:
      - "Collections will appear in the *Site Navigation*."
      - "When usage reaches 100%, CloudCannon locks builds for your *Organization*."
      - "Builds will stay locked until the allowance will reset."
    rationale: "Present tense for consequences reads like a specification; 'will' marks what depends on an action or event. Mirrors STYLE_GUIDE.mdx §1.1.4 (Tense)."
  contractions:
    rule: "Contractions are tone, not for alarms. Use common contractions in neutral explanations. Never use one in a warning or an error: an error message, a Notice that warns about something irreversible or a failure, or any sentence about a failure. Write it out in full there. Mirrors STYLE_GUIDE.mdx §1.2.1 (Contractions)."
    correct:
      - "If HTTPS is already on, you don't need to do anything else."
      - "Deleting an *Organization* cannot be undone."
    incorrect:
      - "Deleting an *Organization* can't be undone."  # contraction in a warning
  unprompted_negatives:
    rule: "A negative statement ('you don't need…', 'this doesn't…', 'X isn't required') earns its place only when the reader of that page has a reason to assume the opposite. A negative the reader isn't considering raises the doubt it then dismisses, and a passage quoted out of context can carry the doubt without the reassurance. Mirrors STYLE_GUIDE.mdx §1.1.5 (Only rule out what the reader expects)."
    test: "Name the assumption the negative corrects and where the reader of this page picks it up. If you cannot, cut it. If the assumption comes from another page or feature, put the contrast on that page."
    still_allowed:
      - "Warnings and irreversibility notices"
      - "Scope statements that stop a reader or AI agent applying the page to the wrong thing ('This article covers Sites, not Projects.')"
    correct:
      - "If HTTPS is already on, you don't need to do anything else."  # the reader on an HTTPS page is asking this
      - "If you only need images, documents, or other assets, your developer may have added folders of them under an *Assets* heading in your *Site Navigation*."  # on the File Browser page, where the assumption arises
    incorrect:
      - "You don't need access to the *Developer* section of the *Site Navigation* to use the *Asset Browser*."  # nothing on the Asset Browser page raises the Developer section
  reader_as_subject:
    rule: "When a sentence says what the reader needs, can do, or must do, make 'you' the subject, never a gerund naming the action ('Removing a *Git Repository* needs…', 'Adding repositories requires…'). A gerund subject leaves the reader out, so they have to work out who the requirement applies to. A sentence that describes what an action does can keep the action as subject ('Detaching an installation stops its *Sites* from syncing.'). Mirrors STYLE_GUIDE.mdx §1.1.2 (Make the reader the subject)."
    correct:
      - "To add a *Git Repository*, you will need a GitHub connection on your account that can reach it."
      - "Detaching an installation stops its *Sites* from syncing."  # describes what the action does
    incorrect:
      - "Adding a *Git Repository* needs a GitHub connection on your account that can reach it."
  paragraph_order:
    rule: "One job per paragraph, in the order the reader needs it. Lead with the condition the reader is in ('If someone has suspended…'), not with a permission or reassurance that buries it ('You can detach … even if…'). Then say what is true and what the reader can do in that condition, including any limit ('as long as you are still a member'). Put a different action in its own paragraph rather than as a closing sentence. State exceptions positively ('Only X have Y'), not as a negative with a qualifier ('X where you only… do not have Y'). Mirrors STYLE_GUIDE.mdx §1.1.2 (One job per paragraph)."
    correct:
      - "If someone has suspended, removed, or reinstalled the CloudCannon GitHub App on GitHub, the installation's *Sites* already cannot sync. You can still detach the installation…"
      - "Only *Cards* for installations you attached have a *Detach* button."
    incorrect:
      - "You can detach an installation even if someone suspended, removed, or reinstalled its CloudCannon GitHub App on GitHub. Its *Sites* already cannot sync… To fix the installation without detaching it, please read…"  # condition buried, alternative action tacked on
      - "*Cards* for installations where you only selected *Git Repositories* do not have a *Detach* button."
  state_once:
    rule: "State each fact once. Clarity is measured by repetition and purpose, not word count. Each cause, fix, outcome, and route to another section appears in one place on the page. Don't re-explain text the app already shows beside the control. Merge paragraphs that route the reader to the same place. Give every action an outcome. Exempt: a procedure that has to stand alone, a fact a section needs to be read on its own (retrieval often returns one section without the rest of the page), and exact UI strings quoted for matching. Never cut a passage only because it is long, or keep one only because it is short. Mirrors STYLE_GUIDE.mdx §1.1.2 (State each fact once)."
    correct:
      - "…shows a notice that reads *This Site's next sync will fail*, says why, and, if you have the `org:settings:git:provider:write` *Permission*, shows a button to fix it."
      - "One paragraph that routes the reader to another section for every case that section covers."
    incorrect:
      - "The same lead-in followed by a list explaining each button's cause, when the notice already states it and the page explains each button elsewhere."  # on-screen echo and repeated fact
      - "Two paragraphs, a few lines apart, that each send the reader to the same section."  # duplicate route
  negate_the_verb:
    rule: "When a sentence needs a negative, put 'not' on the verb ('does not need', 'does not have', 'does not require'), never 'no' on the noun ('needs no', 'has no', 'requires no'). The 'no' form reads clipped and formal, and a scanning reader can miss the negative. Make the reader the subject rather than an action ('Removing X needs no…'); see voice_and_tense.reader_as_subject. UI labels keep their exact wording, such as the *No access* option. Mirrors STYLE_GUIDE.mdx §1.1.5 (Negate the verb, not the noun)."
    correct:
      - "You do not need a GitHub connection to remove a *Git Repository* from an installation."
    incorrect:
      - "Removing a *Git Repository* from an installation needs no GitHub connection."
  user_focused_language:
    rule: "Frame actions and solutions from the user's perspective, not the system's"
    correct:
      - "You can fix this by updating your Collection URLs."
      - "You can address this by configuring the postbuild script."
    incorrect:
      - "Updating your Collection URLs fixes this."
      - "This step covers both."
    also_avoid: "Vague shorthand references like 'both', 'this', or 'these' without spelling out what they refer to. Always write out the full referent."
  experiential_feature_description:
    scope: "Explanation articles and 'What is...' pages within guides only"
    rule: "Describe features from the user's perspective — what they see and can do — rather than the system's internal mechanics"
    correct:
      - "Elements whose source text has changed are highlighted with amber borders."
      - "A floating locale-switching tool appears in the bottom right of the *Visual Editor*."
      - "You can change which version of a page you are seeing."
    incorrect:
      - "The Connector detects all data-rosey-tagged elements and injects the locale switcher interface."
      - "It then connects each tagged element to its corresponding entry in the locale JSON."
    note: "Reserve internal process descriptions ('the system detects… injects… connects…') for 'How it works' subsections or reference documentation."
  describe_dont_sell:
    rule: "Describe what a feature or API does, plainly and accurately. Do not use marketing or value-laden language, and never claim a capability the product does not have."
    reference: "STYLE_GUIDE.mdx §1.1.9"
    avoid_marketing_words:
      - "powerful"
      - "seamless"
      - "effortless"
      - "robust"
      - "intuitive"
      - "blazing-fast"
      - "smart"
      - "useful"
    correct:
      - "Pass an Input configuration to control where the file is uploaded and which asset sources are offered."
      - "Resolves to undefined if the file does not exist."
    incorrect:
      - "Pass an Input configuration to control the upload destination, filename, and allowed types."
      - "Gracefully handles any missing file."
    overstatement_is_a_factual_error: "Most damaging in reference and developer documentation, where readers act on the exact claim. Document only what the implementation does; trace each claim to code, configuration, or observed UI behavior before writing it."
  first_person_plural_we_exceptions:
    articles:
      - article_path: "/documentation/developer-articles/what-is-the-visual-editor-api/"
        note: "Company dogfoods public Visual Editor API (see prose §2.2.5 Exception 1)"
      - filename_pattern: "introduction-to-*.mdx"
        note: "Section-introduction articles may use editorial scaffolding such as 'we cover:' or 'Let's briefly introduce these topics.' Keep to one or two sentences per intro; body must still use 'you' for reader actions (see prose §2.2.5 Exception 2)"
    guide_transition_sentences: "'we'll' is permitted in the closing transition sentence of guide pages (e.g. 'In the next step of this guide, we'll...')"

formatting_rules:
  oxford_comma: true
  sentence_case_headings: true
  ui_elements_italicized: true   # body text only; see headings_no_italics
  code_inline_backticks: true

  spelling:
    rule: "US English spelling everywhere: body text, headings, descriptions, alt text, and glossary entries. Mirrors STYLE_GUIDE.mdx §1.2.5."
    us_not_uk:
      behavior: "behaviour"
      color: "colour"
      center: "centre"
      organization: "organisation"
      organize: "organise"
      customize: "customise"
      optimize: "optimise"
      recognize: "recognise"
      analyze: "analyse"
      catalog: "catalogue"
      license: "licence"
      defense: "defence"
      gray: "grey"
      "canceled, canceling": "cancelled, cancelling"
      "labeled, labeling": "labelled, labelling"
      "traveled, traveling": "travelled, travelling"
      "modeled, modeling": "modelled, modelling"
    exceptions:
      - "Code blocks, configuration keys, inline code, file paths, and quoted external content keep their spelling"
      - "Proper nouns and brand names keep their official spelling"

  punctuation:
    periods_in_lists: "Periods on list items that are complete sentences; none on fragments or single words"
    hyphens: "Hyphens for compound modifiers ('CloudCannon-specific terms')"
    em_dashes: "Sparingly, for emphasis or interruption, with no spaces around them"
    double_hyphens: "Never use -- in prose"
    trailing_prepositions: "Avoid ending a sentence or clause with a preposition; restructure with 'to which', 'for which', 'in which'. Correct: 'Select the domain to which you want to add a certificate.'"
    mirrors: "STYLE_GUIDE.mdx §1.2.1"

  abbreviations:
    first_use: "Spell out an abbreviation on first use, followed by the abbreviation in parentheses ('Single Sign-On (SSO)'). Use the abbreviation alone afterwards."
    no_spell_out: ["API", "URL", "HTML", "CSS", "JavaScript"]
    git: "Git is not an abbreviation; never write GIT"
    mirrors: "STYLE_GUIDE.mdx §1.2.3"

  numbers:
    numerals_for: "10 and above, measurements, percentages, version numbers"
    words_for: "one through nine, unless starting a list or in a technical context"
    sentence_start: "Never start a sentence with a numeral; rewrite or spell it out ('Fifteen templates are available.' or 'There are 15 templates available.')"
    mirrors: "STYLE_GUIDE.mdx §1.2.4"

  arrows:
    rule: "Do not use arrow characters (→, ←, ↑, ↓, ⇒) in prose. Describe sequences, navigation paths, and flow in words. Mirrors STYLE_GUIDE.mdx §1.4.2b."
    correct:
      - "Navigate to the *Allow all branching* setting in the *Details* section under *Project Settings*."
    incorrect:
      - "Navigate to *Project Settings* → *Details* → *Allow all branching*."

  method_references:
    rule: "In body prose, write a method as `*.method()`; the * stands for whatever object the reader calls it on. Name the receiver in words where it matters. In annotations, mirror the annotated code's concrete receiver. In code blocks, use a concrete receiver. Mirrors STYLE_GUIDE.mdx §1.4.3."
    correct:
      - "Call `*.files()` for an array of every file."  # body prose
      - "Call `*.collection()` on the *API Object*."
    incorrect:
      - "Call `api.files()`…"  # body prose bakes in the example variable

  headings_no_italics:
    rule: "Do not italicize CloudCannon terms or UI elements in headings. Headings stay in plain text (sentence case) even where the same term is italicized in body text. Capitalize CloudCannon terms as usual; only the italics are dropped. Also never use comp.GlossaryTerm in a heading. Mirrors STYLE_GUIDE.mdx §1.2.2 (Headings)."
    correct:
      - "Branching from the Main Branch"
      - "What Subscription Plan does my Organization use?"
    incorrect:
      - "Branching from the *Main Branch*"
      - "What *Subscription Plan* does my *Organization* use?"

  bold_usage:
    rule: "Use bold only for headings/labels inside Notice components, for term names in bulleted definition lists (**Term** — definition), and for UI labels in bulleted label lists (***Label* control type** — explanation). Never use bold for emphasis, for UI elements, button or menu names in steps and running prose, or for inline term definitions. Use italics for UI elements and terms, and Notice components for emphasis. Mirrors STYLE_GUIDE.mdx §1.4.2."
    use_for:
      - "Headings, labels, or callouts inside Notice components"
      - "Term names in bulleted definition lists, followed by an em dash and the definition (e.g. * **User** — The Organization Member who wants to access CloudCannon.)"
      - "UI labels in bulleted lists that explain a set of buttons, messages, or other labels the reader may see: bold the label and its control type, keep the label in italics, then an em dash and the explanation (e.g. * ***Unsuspend on GitHub* button** — Someone suspended the CloudCannon GitHub App on the account.)"
    do_not_use_for:
      - "Emphasis (use a Notice component instead)"
      - "UI elements, button names, or menu options in steps and running prose (use *italics*)"
      - "Inline term definitions within sentences or paragraphs"

  emoji_policy:
    general: "Do not use emojis in documentation"
    exceptions:
      - "Guide introduction pages (index.mdx): minimal emoji permitted in the welcome opening"
      - "Guide more-resources pages (more-resources.mdx): minimal emoji permitted in the congratulatory opening sentence"
    limits: "Maximum one emoji per page, only in the permitted locations above"
    never_in: ["body content", "instruction steps", "reference material", "changelogs", "glossary entries", "explanation articles"]

  ui_element_formatting:
    pattern: "*[Element Name]*"
    examples:
      - "*Save* button"
      - "*Site Navigation*"
      - "*+ Add* dropdown"
    name_control_type:
      rule: "When instructing the reader to interact with a control, name its type after the italicized label (button, link, icon, tab, dropdown, field, checkbox, toggle). Never a bare 'Click *X*'. The label is italicized; the type descriptor stays plain (see compound_nouns_with_concepts). Applies most in instruction steps but holds anywhere an interaction is directed. Mirrors STYLE_GUIDE.mdx §1.4.1 (Name the Control Type)."
      correct:
        - "Click the *Apply Coupon* button."
        - "Enter your code in the *Coupon Code* field."
      incorrect:
        - "Click *Apply Coupon*."
      exception: "When the descriptor is part of the literal label (e.g. the *Project Settings* tab), the whole name is the label; do not add a second descriptor."
    interpolated_labels:
      rule: "When a control builds its label from a value (the plan, Project, or Organization Member it acts on), put the variable part in square brackets inside the italics: *Delete [Project Name]*, *View as [Organization Member Name]*, *Select [Plan Name]*. The control-type descriptor stays plain and outside the italics. Never quote only the fixed part of the label, never hardcode one variant, and do not talk around it with a generic phrase — the bracketed placeholder carries the label shape the reader matches against the screen. Mirrors STYLE_GUIDE.mdx §1.4.1 (Labels That Include a Variable)."
      correct:
        - "Click the *Delete [Project Name]* button."
        - "Select the *View as [Organization Member Name]* option."
        - "Click the *Select [Plan Name]* button under the *Subscription Plan* you want."
      incorrect:
        - "Click the *Select* button."            # partial quote; the button reads "Select Standard"
        - "Click the *Select Standard* button."   # hardcodes one variant
        - "Click the button for the plan you want."  # talks around the label
  
  concept_capitalization:
    rule: "Capitalize when referring to CloudCannon-specific concept"
    examples:
      correct:
        - "A Collection is a group of files."
        - "Each collection in your Site..."
      incorrect:
        - "A collection is a group of files."
        - "Each Collection in your Site..."

documentation_types:
  # CloudCannon uses a modified Diátaxis framework with the following types:
  # - Explanation (understanding-oriented)
  # - Instructions (task-oriented, like "how-to guides")
  # - Guides (learning-oriented, like "tutorials")
  # - Glossary (reference)
  # - Changelogs (informational, not part of traditional Diátaxis)

  filename_matches_title:
    rule: "An article's filename (which sets its URL slug) must be the slugified version of its details.title: lowercase, hyphens for spaces, no special characters. Title and slug must always stay in sync."
    on_rename: "If you change a title, rename the file to match in the same change, update every link and related_articles entry pointing to it, and add a redirect in .cloudcannon/routing.json if the old URL has shipped to main."
    exception: "Changelogs use a date-prefixed descriptive slug (MM-DD_descriptive-title.mdx), not the title."

  changelog:
    diataxis_category: "informational"
    purpose: "Document product changes and updates over time"
    filename_pattern: "MM-DD_descriptive-title.mdx within changelogs/YYYY/"
    required_front_matter:
      - "_schema"
      - "title"
      - "date (ISO 8601 in New Zealand time: +13:00 during NZ Daylight Time, late September to early April, +12:00 otherwise; publish time; drives ordering)"
    title_fallback: "general-fixes (when a release has no notable features)"
    scope: "Document only features shipped to all users. Exclude Internal Beta, Private Beta, and otherwise unreleased features (terminology.release_stages), along with their supporting plumbing (error handling, migrations, API wiring), even if merged during the period covered. Announce Public Beta features as Public Beta."
    introduction: "One or two sentences summarizing the release: its primary features or improvements, and any important bug fixes. Mirrors STYLE_GUIDE.mdx §2.1.3."
    required_sections:
      - "Features & Improvements"
      - "Fixes"
    dependency_rollup: "Roll up Dependabot/npm_and_yarn/bundler/patch-only bumps into a single closing Fixes line: 'Updated dependencies to patch security vulnerabilities.'"
    tense: "past"
    entry_shape: "Lead with a past-tense verb, then an 'allowing you to…' capability clause, then locate the controls descriptively. Convey what the reader can now do via 'allowing you to…', never 'You can now…'. Pattern: Added *[Name]*, allowing you to *[capability]*. [Where the controls live, stated descriptively.]"
    entry_reason: "Every entry gives the reader a reason. The 'allowing you to…' clause states what the reader gains, never a restatement of the feature's name. Renames, moves, and changed defaults also state why (why the name changed, what the new location or default changes for the reader). When a new option sits alongside an existing one that still works, say what the new option does that the existing one could not, and that the existing one is unchanged, so readers don't assume they must migrate."
    api_changes: "List API changes in the API changelog (documentation_types.api_changelog), not the main changelog. End Features & Improvements with this sentence, word for word: 'Updated the CloudCannon API, which is in Public Beta. For more information, please read our [API changelog](/documentation/developer-reference/api/changelog/).' An update that changes only the API can have the standard sentence as its only entry."
    nested_detail: "Sub-bullets explaining how a feature works keep a past-tense lead and describe behaviour in the descriptive present; never instructional ('You can now…', 'Click Save')."
    grouping: "When a release changes several areas of CloudCannon, group Features & Improvements under ### headings, one per theme. Order groups by what readers meet first: the UI they open, then setup and configuration, then administration (emails, billing). End with an 'Other improvements' group; the api_changes sentence stays its last entry. Sentence case, plain text headings. Fixes is not grouped. Mirrors STYLE_GUIDE.mdx §2.1.3 (Grouping a Large Release)."
    headline_and_detail: "Each top-level bullet is a headline: past-tense verb, 'allowing you to…' clause, documentation link. Mechanics (controls added, timings, edge cases) go in sub-bullets. Mirrors STYLE_GUIDE.mdx §2.1.4 (Headline and Detail)."
    permissions: "Name a permission only when it gates a whole page or area. Leave it out of entries about a single button or control; the linked article carries it. Mirrors STYLE_GUIDE.mdx §2.1.4 (Permissions in Changelog Entries)."
    avoid:
      - "You can now… (present-tense instruction)"
      - "Go to X to… (instructional rather than descriptive)"
    preferred_verbs:
      - "Added"
      - "Changed"
      - "Improved"
      - "Removed"
      - "Fixed"
  
  api_changelog:
    purpose: "Record every change to the CloudCannon API, its endpoints, and its fields"
    location: "developer/reference/api/changelog/YYYY/MM-DD_descriptive-title.mdx"
    url: "/documentation/developer-reference/api/changelog/ (list), with an RSS feed at /documentation/developer-reference/api/changelog/feed.xml"
    required_front_matter:
      - "_schema"
      - "title (names the change to the API, sentence case)"
      - "date (same rules as changelog; matches the main changelog entry for the same update)"
    introduction: "One or two sentences starting 'This update…' that say what changed and call out anything that breaks existing code"
    sections_in_order:
      - "Added: new endpoints, fields, parameters, and filters"
      - "Changed: changed behavior, responses, status codes, permissions, and limits"
      - "Deprecated: still works but has a replacement; name the replacement in the same bullet"
      - "Removed: endpoints, fields, values, filters, and sorts that no longer work"
      - "Fixes: bugs in the API, starting 'Fixed an issue where…'"
    omit_empty_sections: true
    style: "Same as changelog: past tense, leading verb, 'allowing you to…', entry_reason"
    endpoints: "In code with method and full path (GET /api/v0/...). Later endpoints in the same bullet may shorten the shared path with '…'"
    breaking_changes: "Describe in terms of what existing code sees (a moved field, a changed response shape)"

  explanation:
    diataxis_category: "understanding-oriented"
    purpose: "Help users understand concepts, features, context, and best practices"
    filename_patterns:
      concept_definition: "what-is-*.mdx"
      mechanism_question: "how-do-*.mdx | how-does-*.mdx"
      context_benefits: "why-*.mdx"
      best_practices: "best-practice-*.mdx | best-practices-*.mdx"
      section_introduction: "introduction-to-*.mdx"
    title_patterns:
      concept_definition: "What is|What are"
      mechanism_question: "How do|How does"
      context_benefits: "Why [action/feature]"
      best_practices: "Best practice for|Best practices for"
      section_introduction: "Introduction to"
    mechanism_question_vs_instructions:
      rule: "An interrogative title starting 'How do' or 'How does' and ending in a question mark is an Explanation article — it asks how something works. The Instructions pattern 'How to [action]' is task-oriented and takes no question mark. Mirrors STYLE_GUIDE.mdx §2.2.3 and §2.3.3."
      explanation: ["How do Partners access their Client Organizations?", "How does billing work in the Partner Program?"]
      instructions: ["How to publish a Site"]
    required_front_matter:
      - "_schema: default"
      - "_uuid: [auto-generated UUID]"
      - "_created_at: [auto-generated timestamp]"
      - "details.title"
      - "details.description"
      - "details.image"
      - "details.category: [Explanation]"
      - "details.related_articles: [optional array, max 3 items]"
      - "author_notes.docshots"
    docshots_values:
      "Added!": "Every CloudCannon app screenshot the article needs is present as a DocShot."
      "Needs docshots": "The article needs one or more CloudCannon app screenshots that do not exist yet."
      "Not applicable": "The article does not need any CloudCannon app screenshots (e.g. it only has diagrams, code examples, or no images). Do not use this when a screenshot is warranted but missing — that is 'Needs docshots'."
      warranted_test: "Whether a screenshot is needed is defined by docshot.warranted. These three values are unanswerable without it."
    related_articles_structure:
      max_items: 3
      _type: ["developer_articles", "user_articles", "developer_guides", "user_guides"]
      item: "[UUID of related article]"
      guide_link_rule: "When linking to a guide, include only one page from that guide (normally the index). Do not list multiple pages from the same guide as separate items."
    structure_varies_by_type:
      concept_definition:
        - "Opening definition"
        - "Context and purpose"
        - "Features and functionality"
        - "Related information"
      mechanism_question:
        - "Opening answer to the title question"
        - "How it works"
        - "Variations and limits (optional)"
        - "Related information"
      context_benefits:
        - "Introduction"
        - "Benefits and use cases"
        - "How it works (optional)"
        - "Limitations (optional)"
        - "Related information"
      best_practices:
        - "Introduction"
        - "Best practices (multiple sections)"
        - "Related information"
      section_introduction:
        - "Opening paragraph (who the articles are for, why it matters)"
        - "Topic summary (bullet list; order must match navigation order)"
        - "Topic sections (## heading per group; link order must match navigation order; do not cross-reference articles from other sections)"
  
  guide:
    diataxis_category: "learning-oriented"
    purpose: "Provide hands-on learning experiences through complete workflows"
    filename_pattern: "[descriptive-name].mdx"
    required_files:
      - "index.mdx"
      - "_data.yml"
    data_yml:
      rule: "Every guide has a _data.yml at the root of its folder. Its _schema is guide_data, not default; default breaks the guide. Mirrors STYLE_GUIDE.mdx §2.4.1a."
      fields:
        - "_schema: guide_data"
        - "guide_title (shown in the sidebar and guide listing; independent of the folder name, which sets the URL slug)"
        - "guide_summary (one line, shown in guide listing cards)"
        - "guide_icon (URL to the icon image)"
        - "guide_icon_invert_for_dark_mode (true for icons that need inverting on dark backgrounds)"
        - "initial_section_heading (default: In this guide)"
      registering: "Developer guides register in developer/guides/index.mdx (_schema: guide_landing_page) by adding the guide index.mdx UUID. _data/combined_guides.yml covers user guides only."
    required_front_matter:
      - "_schema: default"
      - "_uuid: [auto-generated UUID]"
      - "_created_at: [auto-generated timestamp]"
      - "details.title"
      - "details.order"
      - "details.image"
      - "details.description"
      - "details.start_nav_group: [null or section name string to group pages]"
      - "details.related_articles: [typically null]"
      - "author_notes.docshots: [Added! | Needs docshots | Not applicable]"
    index_title: "Introduction"
    note: "Guides use nested 'details' structure like articles"
    description_length:
      target_characters: 125
      note: "Aim for ~125 characters; fits on a single line in guide listing cards without truncation"
      no_colons: "Do not use colons (:) in description field values — they cause the Lume build to fail."
    related_articles: "Always null; guide pages are linked via the guide's own navigation, not the related articles widget"
    self_contained_context:
      rule: "A reader should never have to leave a guide page to understand it. Where a guide depends on a concept an article already documents, RESTATE that concept in the guide rather than linking out for the definition. This is deliberate duplication and is the exception to documentation_architecture.single_source_of_truth, which governs articles competing in search. Mirrors STYLE_GUIDE.mdx §2.4.6a."
      established_examples:
        - "developer/guides/getting-started-with-cloudcannon/your-organization-on-cloudcannon.mdx — 'What is an Organization?'"
        - "user/guides/subscribe-to-cloudcannon/choose-your-subscription-plan.mdx — 'Compare Subscription Plans'"
        - "user/guides/editing-in-cloudcannon/publishing-your-changes.mdx — 'What is a Publishing workflow?'"
        - "developer/guides/bookshop-astro-guide/using-structures.mdx — 'What are Structures?'"
      extent: "Restate as much as the reader needs to follow the page, and no more. A guide page is not a second home for the concept; it carries the part the task depends on, in the guide's own framing."
      conditions:
        glossary_terms: "Every CloudCannon concept a guide restates takes a comp.GlossaryTerm on its FIRST mention on that page. This is what keeps restatement safe — the glossary entry stays the single source, the guide supplies the framing."
        assumptions_in_index: "Assumptions about the reader's state (what they have set up, their Subscription Plan, their access) or prior knowledge go in the guide's index.mdx prerequisites, using the 'Before we begin, this guide assumes…' pattern. A guide that restates concepts but hides its assumptions has moved the problem, not solved it."
        link_for_depth_not_definition: "Keep the cross-link to the article, but it must offer MORE than the guide covers ('For everything an Organization contains, please read our documentation on…'), never supply something the reader needed in order to continue."
    prose_over_numbered_steps:
      rule: "Guide pages use prose paragraphs for sequential content, not numbered lists"
      rationale: "Guides are learning-oriented; prose feels collaborative and readable. Numbered steps belong in instruction articles only."
      code_blocks: "Place code blocks between prose paragraphs at natural break points, not nested inside list items"
      correct: "Navigate to the relevant *Collection* and enable *Configuration Mode*... Click *Edit Advanced*... enter your template string..."
      incorrect: "1. Navigate to the *Collection*. 2. Enable *Configuration Mode*. 3. Click *Edit Advanced*."
    intra_guide_navigation:
      closing_cta_rule: "Do not end guide pages with standalone closing-CTA paragraphs (e.g. 'For more information, please read...') that link to another page in the same guide"
      preferred_pattern: "Inline forward references only: embed the link naturally in surrounding prose (e.g. 'We'll discuss this further [later in this guide](/documentation/...)')"
      also_avoid: "Standalone 'For more information, see...' sentences at the end of a page when the target is within the same guide"
      transition_sentence:
        rule: "End every guide page (except the index and more-resources pages) with a brief unlinked transition sentence previewing the next step"
        pattern: "In the next step of this guide, we'll [describe what the next page covers]."
        note: "This is distinct from a closing CTA — it does not link to the next page, it simply signals what's coming. 'we'll' is permitted in this sentence as part of the collaborative guide voice."
        examples:
          - "In the next step of this guide, we'll install Rosey and set it up on your Site from scratch."
          - "In the next step of this guide, we'll configure your Collection URLs so the Visual Editor can find your pages."
    more_resources_page:
      purpose: "Closing page of every guide; congratulates the reader and points to next steps"
      emoji: "A single emoji is permitted in the congratulatory opening sentence (e.g. 🎉)"
      required_elements:
        - "Congratulatory opening sentence acknowledging guide completion"
        - "Support callout linking to https://cloudcannon.com/support/ (HTML anchor) and CloudCannon Community (external link with target=_blank rel=noopener)"
        - "Contextual section headings (## level) that describe what the reader can do next, not bare topic labels"
        - "One-sentence prose intro before each bullet list explaining why these resources are useful"
        - "Bullet list entries formatted as: [Link text](/path/) — One sentence description"
      heading_examples:
        correct: ["Go further with Rosey", "CloudCannon configuration"]
        incorrect: ["Rosey", "CloudCannon"]
  
  instructions:
    diataxis_category: "task-oriented"
    purpose: "Provide step-by-step guidance for specific tasks"
    filename_pattern: "[action-verb]-*.mdx"
    title_patterns:
      - "Add a [thing]"
      - "Configure [feature]"
      - "Create a [thing]"
      - "Enable [feature]"
      - "Connect [integration]"
      - "How to [action]"
    title_mood:
      rule: "Imperative mood (base form of the verb), matching how readers search. Never a gerund. Mirrors STYLE_GUIDE.mdx §2.3.3."
      correct: ["Add a file", "Configure your collections", "Create a schema"]
      incorrect: ["Adding a file", "Configuring your collections", "Creating a schema"]
    required_front_matter:
      - "_schema: default"
      - "_uuid: [auto-generated UUID]"
      - "_created_at: [auto-generated timestamp]"
      - "details.title"
      - "details.description"
      - "details.image"
      - "details.category: [Instructions]"
      - "details.related_articles: [optional array, max 3 items]"
      - "author_notes.docshots: [Added! | Needs docshots | Not applicable]"
    related_articles_structure:
      max_items: 3
      _type: ["developer_articles", "user_articles", "developer_guides", "user_guides"]
      item: "[UUID of related article]"
      guide_link_rule: "When linking to a guide, include only one page from that guide (normally the index). Do not list multiple pages from the same guide as separate items."
    step_format: "numbered_list"
    lead_in_sentence:
      rule: "Introduce every numbered list with a stem sentence naming the task and ending in a colon (e.g. 'To switch Organizations:'). Never jump from a heading straight into step 1."
      rationale: "The reader must know what the steps accomplish before following them."
    alternative_methods:
      rule: "When a task can be done more than one way, give each method its own section with a complete procedure: a lead-in sentence, numbered steps, and an outcome sentence. Use ## for each method, or ### when both methods sit under a topic ## heading. Mirrors STYLE_GUIDE.mdx §2.3.5 (Alternative Methods)."
      configuration_mode_and_file:
        order: "Configuration Mode section first, Configuration File section second, so the file method sits directly before any sections built around configuration examples."
        headings: "[Task] with Configuration Mode / [Task] from your Configuration File"
        no_save_step: "Configuration Mode changes take effect straight away but stay unsaved, so the procedure has no save step. The outcome sentence follows the last step and is followed by: \"Your [change] is an unsaved change to [the file]. To keep it, [save your changes](/documentation/user-articles/save-your-changes/).\" Name the change and the file it lands in, e.g. \"Your new entry is an unsaved change to your *CloudCannon Configuration File*.\""
        configuration_mode_intro: "Open the Configuration Mode section with this paragraph, before the lead-in sentence, with comp.GlossaryTerm (/user/glossary/c/configuration-mode.yml) on Configuration Mode at its first mention: '*Configuration Mode* lets you update your *CloudCannon Configuration File* from the pages it configures in CloudCannon. For more information, please read our documentation on [what Configuration Mode is](/documentation/developer-articles/what-is-configuration-mode/).'"
      correct:
        - "## Add an Asset Browser with Configuration Mode, then ## Add an Asset Browser from your Configuration File"
      incorrect:
        - "## Add an Asset Browser, with Configuration Mode as a prose subsection after the file steps"
    prerequisites:
      rule: "When a task depends on prior setup or a separate action, state it as a prerequisite BEFORE the ordered list — in the intro prose, a 'Before you...' section, or the pattern 'Before we begin, this article assumes...'. Never encode a prerequisite as a numbered step; steps are actions within THIS task. Link to the prerequisite instructions."
      example: "Before we begin, this article assumes you have already configured your Collections."
      mirrors: "STYLE_GUIDE.mdx §2.3.4 item 2 (Prerequisites)"
    navigation_flow_pattern:
      rule: "When a task starts by navigating from the App Sidebar, open the steps in this order: start from the App Sidebar, select an item from the browser, navigate to sub-items if applicable, then open the relevant modal or section. Mirrors STYLE_GUIDE.mdx §2.3.5 (Navigation Flow Pattern)."
      example:
        - "Navigate to the *Domains Browser* by clicking *Domains* in the *App Sidebar*."
        - "Select the domain to which you want to add a certificate."
        - "Under the *Subdomains* heading, click the card for the subdomain…"
        - "Click the *Configure* button under the *SSL* heading."
    numbered_steps:
      content: "imperative_actions_only"
      explanations: "prose_before_list | prose_after_list | prose_between_two_complete_lists"
      assume_preceding_steps_complete: "Assume the reader has completed every earlier step. A step can rely on the state earlier steps leave behind, including the result of an earlier optional step. Do not add caveats to a step about what an earlier step makes available (e.g. 'This field is available once you select a *Site*'), and do not flag such dependencies in review. Prerequisites from outside the procedure still belong before the list (see prerequisites). Mirrors STYLE_GUIDE.mdx §2.3.5 (Numbered Lists for Steps)."
      outcome_then_media: "The final outcome sentence ('CloudCannon will...') goes immediately after the numbered list. Any comp.DocShot or screenshot belongs AFTER the outcome sentence, not between the last step and the outcome. Order: steps -> outcome sentence -> DocShot. Mirrors STYLE_GUIDE.mdx §2.3.5 (Describe Outcomes)."
      avoid_in_step_text:
        - "Conceptual or background explanation that does not advance the task"
        - "Definitions, rationale, or API behavior unless phrased as the next action"
      code_blocks_after_list:
        note: "After the final n. step with no n+1 following the block counts as after_last_step, not code_blocks_interrupting_ordered_lists"
  
  glossary:
    diataxis_category: "reference"
    purpose: "Provide quick lookup of terminology and definitions"
    when_to_create:
      rule: "Create a glossary entry for terms readers need to understand CloudCannon. Not limited to CloudCannon-coined terms — also create one for an important general/industry concept when CloudCannon's use of it is more specific than, or slightly different from, the general meaning."
      qualifies_when_any:
        - "CloudCannon-specific concept, feature, or UI element (Collection, Visual Editor, Publishing Workflow)"
        - "General/industry term the reader needs to use CloudCannon, where CloudCannon's use is specific or slightly different (e.g. hosting bandwidth, build time, add-on, overage — CloudCannon defines what counts, how it's measured, and what happens at a limit)"
        - "Term readers repeatedly encounter in the app or docs and benefit from an inline first-mention definition"
      does_not_imply_italics: "A glossary entry alone does NOT make a term an italicised CloudCannon term. Italicisation on subsequent mentions is governed by the italicization_rules list; generic concepts with a glossary entry stay plain text after first mention."
    filename_pattern: "[first-letter]/[term-name].yml"
    location: "user/glossary/"
    required_fields:
      - "_schema: default"
      - "glossary_term_name"
      - "term_description"
      - "documentation_link"
    description_length:
      target_sentences: "2-3"
      target_percentage: "80%"
      acceptable_short: "1 sentence for patterns (inputs, SSGs, file formats)"
      acceptable_long: "4+ sentences for complex features"
      max_words: 100
    
    sentence_structure:
      sentence_1: "Core definition - What is it?"
      sentence_2: "Context and purpose - How is it used?"
      sentence_3_optional: "Additional context, cross-references, usage notes"
    
    abbreviation_format:
      rule: "An abbreviation's entry names the abbreviation and opens its description with 'An abbreviation of [Full Term].' Mirrors STYLE_GUIDE.mdx §2.5.7."
      example: "glossary_term_name: SSO / term_description: An abbreviation of Single Sign-On. SSO allows users to authenticate once and gain access to multiple systems without re-entering credentials."

    italicization_rules:
      use_asterisks_for:
        ui_components:
          - "Visual Editor"
          - "Content Editor"
          - "Data Editor"
          - "Source Editor"
          - "Data Panel"
          - "App Sidebar"
          - "Site Header"
          - "Site Navigation"
          - "Section Navigation"
          - "Trial Countdown"   # the days-remaining trial indicator in the App Sidebar
          - "Collection Browser"
          - "File Browser"
          - "Asset Browser"
          - "Sites Browser"
          - "Organizations Browser"
          - "Filter Bar"   # the filter element above a list; the button inside it is Add Filter
          - "Card"         # the repeated item block used throughout the app: browsers, lists, and inside inputs
          - "Error Card"   # the red card the Visual Editor renders in place of an Editable Region it cannot render; capitalized but NOT asterisked inside DocShot alt text, which is plain text
          - "Context Menu" # the menu a control opens in place; written as "the *Context Menu*", never prefixed with its heading
          - "Configuration Mode"
        core_concepts:
          - "Site"
          - "Organization"
          - "Project"
          - "Collection"
          - "Dataset"
          - "Organization Member"
          - "Permission Group"
          - "Default Permission Group"
          - "Custom Permission Group"
          - "Partner Organization"
          - "Client Organization"
          - "Editable Region"
          - "API Key"
          - "Permission"
          - "Scope"
          - "Exception"
          - "Resource"
          - "Base Domain"
          - "Subdomain"
          - "Redirect Subdomain"
          - "Site Subdomain"
          - "Schema"
          - "Structure"
          - "Configuration File"
          - "API Object"
          - "Pull Request"
          - "Git Provider"
        features:
          - "Build"
          - "Git Repository"
          - "Publish Branch"
          - "Custom Domain"
          - "Testing Domain"
          - "Guest Access"
          - "Site Sharing"
          - "Publishing Method"
          - "Publishing Workflow"
          - "Hosting Bandwidth"
          - "Build Time"
          - "Add-On"
          - "Overage"
          - "Billing Period"
          - "Free Trial"
          - "Access Review"
          - "Seat"
          - "Health Check"
          - "Fallback Redirect"
          - "SSL Certificate"
          - "Custom SSL Certificate"
          - "DNS Provider"
          - "Visual Data Previews"
          - "Visual Data Bindings"
        all_input_types: true
      
      do_not_italicize:
        - "account, user"
        - "file, files, assets, uploads"
        - "permission, scope, exception — ONLY in the generic English or verb/action sense; the CloudCannon concepts *Permission*, *Scope*, *Exception* are italicised (see concept_vs_action)"
        - "layout, routing, markup, link"
        - "building, editing, syncing (verbs)"
        - "DAM, SSG, API, CDN, DNS, HTTP, CORS, XSS, SSO, SAML"
        - "Git, GitHub, GitLab, Bitbucket"
        - "HTML, CSS, JavaScript, YAML, JSON, Markdown, MDX"
        - "browser (web browser), domain (general concept), email, URL"
        - "AWS, Azure, Make, Zapier, Okta"
      
      possessive_forms: "Include apostrophe-s inside italics (*Site's*)"

      concept_vs_action:
        rule: "Permission, Scope, and Exception are CloudCannon concepts that share a word with ordinary English. Italicise the NOUN (the object/field/value you configure, or the set someone holds); keep plain only the being-allowed or generic sense. Mirrors STYLE_GUIDE.mdx §1.4.1 Concept vs. Action."
        italic_when_concept:
          - "*Permission* — the noun: a configured object, or the set someone holds (add a *Permission*; the *Permission* `site:file:write`; *Permissions* control what actions you can perform; a *Group's* *Permissions*)"
          - "*Scope* — the field on a permission (labeled *Scope* in the *Add Permission* modal); italicise it whenever it names the field, including in '[value] scope' phrases (a Global *Scope*; a *Site* *Scope*; each permission has a *Scope*; change the *Scope* to *Site*). Its concept values *Project*, *Site*, *Group*, *Base Domain* are italicised; Global stays plain — it is a value, not a separate concept"
          - "*Exception* — a subtractive rule in a *Custom Permission Group* (add an *Exception*; *Exceptions* let you exclude files)"
        plain_when_generic:
          - "permission — ONLY the being-allowed sense, 'permission to [do something]' (you have permission to publish; give someone permission to edit)"
          - "scope — generic sense only (out of scope; the scope of the project)"
          - "exception — generic sense only (the exception is `site-branch`; with the exception of)"

      subdomain_vs_dns_subdomain:
        rule: "Italicize *Subdomain* (and the compounds *Redirect Subdomain* and *Site Subdomain*, one italic span each) when it names the CloudCannon object you add to a Custom Domain: it serves Sites or redirects, has its own page, hosting, HTTPS, and DNS settings, and is listed on the Subdomains tab. Keep 'subdomain' plain in the generic DNS sense, for an address that is not a CloudCannon object. Headings and link text capitalize without italics. App UI labels (*Add subdomain* button, *Delete subdomain* button) and quoted app messages stay verbatim. Mirrors STYLE_GUIDE.mdx §1.4.1 (Subdomain vs. subdomain)."
        italic_when_concept:
          - "add a *Subdomain* to your *Custom Domain*"
          - "the *Subdomain* page"
          - "a *Site Subdomain* with no *Site* yet"
          - "delete a *Redirect Subdomain*"
        plain_when_generic:
          - "subdomains you haven't set up"
          - "an unconfigured subdomain such as typo.example.com"
          - "the wildcard certificate covers one level of subdomain"

      unlabelled_containers_are_still_terms:
        rule: "A UI element does not need a visible label in the app to be a CloudCannon term. Containers such as the Filter Bar, a Card, or the App Sidebar are named by the documentation even though the app renders no such string — the app labels the controls INSIDE them (Add Filter, Save). Never conclude a term is invented because it cannot be found in app source, and never rename a container to match a button it contains. Verify a container's name against existing documentation usage, not a source search. Mirrors STYLE_GUIDE.mdx §1.4.1."
        examples:
          - "*Filter Bar* is the element; *Add Filter* is the button inside it"
          - "*Card* is the element; the app labels no string 'Card' in a list view"

      compound_nouns_with_concepts:
        rule: "When a CloudCannon concept is followed by a generic descriptor (page, tab, section, view, link, button), italicise only the concept, not the descriptor"
        examples:
          correct:
            - "at the top of your *Project* page"
            - "click the *Publishing* link in the *Site Navigation*"
            - "the *Pull Requests* tab groups *Pull Requests*"
          incorrect:
            - "at the top of your *Project page*"
            - "click the *Publishing link* in the *Site Navigation*"
        exception: "Italicise the whole literal UI element name when the descriptor is part of the label (e.g. *Project Settings* is the actual tab label)"

      access_review_artifact_vs_practice:
        rule: "Italicise *Access Review* when it names the CloudCannon artifact, the CSV an Owner exports from the Members tab on the People page. Leave 'access review' plain when it names the audit activity the file supports. The file is the term; the practice is not. Mirrors STYLE_GUIDE.mdx §1.4.1."
        correct:
          - "export an *Access Review*"
          - "an *Access Review* lists every membership"
          - "run an access review each quarter"
        incorrect:
          - "run an *Access Review* each quarter"  # names the practice, not the file

      free_trial_vs_trial:
        rule: "Italicise *Free Trial* when it names the feature. Leave bare 'trial' lowercase and plain when it names a period or duration rather than the feature. Same split as named_resource_vs_quantity. Mirrors STYLE_GUIDE.mdx §1.4.1."
        correct:
          - "an *Organization* starts on a *Free Trial*"
          - "how long the trial lasts"
          - "your trial period has ended"
        incorrect:
          - "how long the *Trial* lasts"

      seat_names_the_resource:
        rule: "*Seat* is the unit of paid capacity a Subscription Plan includes; an Organization Member is a person who occupies one. Seats are COUNTED, not measured, so unlike Hosting Bandwidth and Build Time there is no lowercase quantity form — always capitalised and italicised, like Custom Domain. Mirrors STYLE_GUIDE.mdx §1.4.1."
        correct:
          - "your *Subscription Plan* includes three *Seats*"
          - "inviting an *Organization Member* uses a *Seat*"
          - "each *Site* with *Guest Access* turned on uses a *Seat*"
        incorrect:
          - "*Seats* can publish"          # Seats are capacity, not people
          - "invite a *Seat*"              # you invite an Organization Member into a Seat
          - "you have used three seats"    # no lowercase quantity form
        prefer_over_member_count: "Where a sentence is about capacity being consumed, including by things that are not people, use Seat. 'Each Site with Guest Access turned on counts as one Organization Member' reads as a category error — the Site is not a member of anything. Write 'uses one Seat'."

      health_check_names_the_check:
        rule: "Health Check is one of CloudCannon's automated checks on an Organization — a failed build or sync, a Custom Domain that is not resolving, an expiring SSL certificate, a Free Trial ending, a Subscription needing attention, an inactive client. Italicise the named check whether singular or plural; leave 'health' plain where it describes a condition rather than the feature. Mirrors the artifact/practice split for Access Review. Mirrors STYLE_GUIDE.mdx §1.4.1."
        correct:
          - "a *Health Check* failed on one of your *Sites*"
          - "your *Health Checks* are grouped by severity"
          - "a summary of your client health"      # condition, not the feature
          - "CloudCannon groups your *Health Checks* under *Danger*, *Warning*, *Informational*, and *Passed*"
        incorrect:
          - "a health check failed"                 # names the feature, so capitalise and italicise
          - "a summary of your client *Health*"    # condition, not the feature
        severity_groups_are_ui_labels: "The groupings a check is listed under (Danger, Warning, Informational, Passed) are UI labels — italicise them as UI elements, not as features."
        three_forms:
          rule: "The same word carries three forms, distinguished by what it names. Pick by referent, not by position."
          feature: "*Health Check* — one automated check ('a *Health Check* failed on one of your *Sites*')"
          tab_label: "*Health* — the UI label of the tab listing the checks on the Organization Home page ('open the *Health* tab')"
          condition: "health — a condition rather than the feature, stays plain lowercase ('a summary of your client health')"

      bare_members_capitalization:
        rule: "Bare 'Members' is capitalized when it names the UI or stands in for the full member term. The Members tab under Org Settings and the controls beside it take the app's capital (Add Members), matching Groups / Add new Group. In prose, capitalize Members as shorthand only where the full member term is already established in the same passage. Leave 'members' lowercase where it names membership of a Permission Group, a Group, or a Site rather than of the Organization — that sense describes a relationship, not the term. Test by substitution: if the full member term fits, capitalize. Mirrors STYLE_GUIDE.mdx §1.4.1."
        correct:
          - "Open the *Members* tab."
          - "Click the *Add Members* button."
          - "Manage your *Organization Members* and *Permission Groups*. Add or remove *Members* from your *Organization*."
          - "Permissions define what the members of this Group can do."
        incorrect:
          - "Open the *members* tab."           # UI label takes the app's capital
          - "Click the *Add members* button."   # matches Add new Group
          - "add Members to a *Permission Group*"  # Group membership is relational, stays lowercase

      named_resource_vs_quantity:
        rule: "Applies to the MEASURED resources (Hosting Bandwidth, Build Time): CloudCannon terms when you name the resource, but ordinary nouns when you state an amount. Italicise the named resource/feature/graph; leave the measured quantity in plain lowercase. A resource's billable-concept name and its UI-element label can differ (billed as 'Extra hosting bandwidth' -> term *Hosting Bandwidth*; the graph/tab that displays it -> label *Bandwidth*); italicise each as it appears and match the app for UI labels."
        measured_resources: ["Hosting Bandwidth", "Build Time"]
        examples:
          correct:
            - "your plan includes 100 GB of *Hosting Bandwidth*"  # named resource
            - "a set amount of bandwidth / purchase additional bandwidth"  # quantity
            - "the *Build Time* graph on the *Usage* tab"  # named graph
            - "you have used three hours of build time"  # quantity
          incorrect:
            - "a set amount of *Hosting Bandwidth*"  # quantity, not the named resource
        add_on_and_overage_always_capitalised: "Add-On and Overage are named mechanisms, not measured quantities — always capitalised + italicised (*Add-Ons*, *Overages*, *Add-On* charges, an *Add-On*'s cost). No lowercase quantity form. Note the capital O in Add-On."

      group_names_in_permissions_notices:
        rule: "Inside permissions notices, italicise individual Permission Group names (Owners, Developers, Editors, Technical Editors, Billing) as well as the broader *Default Permission Groups* / *Custom Permission Groups* link text"
        examples:
          correct:
            - "Members of the *Owners* and *Developers* [Default Permission Groups]"
            - "Members of the *Editors* and *Technical Editors* [Default Permission Groups]"
          incorrect:
            - "Members of the Owners and Developers [Default Permission Groups]"
        note: "Applies inside permissions notices. Body prose discussing groups as a category can stay plain."

      specific_group_names_in_body_prose:
        rule: "When body prose names a specific Permission Group, put the group name and 'Permission Group' in ONE italic span: *Owners Permission Group*, *Billing Permission Group*, *Partner Permission Group*. Use the plural where the app's group name is plural (Owners, Editors, Technical Editors). Never split into two spans, and never singularise a plural group name."
        add_default_when: "Insert 'Default' only when the default-vs-custom distinction is doing work in the sentence, normally a comparison with *Custom Permission Groups*: *Owners Default Permission Group*."
        shorthand: "'*Owners* group' is acceptable in running prose after the full name has been used."
        scope_note: "Does not change group_names_in_permissions_notices, which governs the notice pattern *Owners* [Default Permission Groups](...)."
        partner_group_in_permissions_notices:
          rule: "An action gated on Organisation#user_owner? is available to the *Owners* group AND the *Partner* group, because the policy matches creation_type ['owner', 'partner']. Name both in one clause using the multi-group notice pattern. The notice is that clause plus, where it applies, the Custom Permission Group sentence — nothing else."
          form: "Members of the *Owners* and *Partner* [Default Permission Groups](/documentation/user-articles/what-are-default-permission-groups/) can [action]. [Custom Permission Groups](/documentation/developer-articles/what-are-custom-permission-groups/) cannot be granted this permission."
          partner_is_a_default_group: "Include 'Default' in the link text. *Partner* is a Default Permission Group — auto-created rather than custom — even though it is not one of the five every Organization has."
          custom_group_clause: "The second sentence is conditional: include it only when no permission string exists for the action, so the gate cannot be granted à la carte. Verify against the permission registry before claiming it. Write it exactly as in the form — plural 'Custom Permission Groups', the whole phrase as the link text, 'cannot be granted this permission'."
          client_organization_scope: "The *Partner Permission Group* exists only in a Client Organization. Do not state that inside the notice; the notice names who can act, not where the group comes from. Where a reader needs the qualifier, put it in body prose."
          never: "Do not omit *Partner* from an owner-gated action on the assumption that Owners covers it. Do not singularise 'Custom Permission Groups', and do not write the clause as 'no Custom Permission Group can be granted this action'."
        examples:
          correct:
            - "Members of the *Owners Permission Group* in your *Partner Organization* see every client."
            - "Only members of the *Owners Default Permission Group* can view, create, and delete *API Keys*. You can grant each of these actions to a *Custom Permission Group*."  # comparison, so Default earns its place
          incorrect:
            - "Members of the *Owners* *Permission Group*…"        # two spans
            - "Members of the *Owner Permission Group*…"           # singular; the group is named Owners
            - "CloudCannon adds you to the *Owners Default Permission Group*."  # nothing contrasted; drop Default

    cross_reference_rules:
      italicize_cloudcannon_terms: true
      includes: "UI elements, core concepts, and features"
      do_not_italicize: "generic terms, external services, file formats"
      examples:
        correct:
          - "Once you group your files into *Collections*, they appear in the *Site Navigation* for easy access."
          - "*Organization Members* are invited to your *Organization* to collaborate on *Sites*."
          - "Each *Organization Member* has permissions assigned through *Permission Groups*."
        incorrect:
          - "Collections appear in the Site Navigation."  # Should italicize CloudCannon terms
          - "Each Organization Member belongs to at least one Permission Group."  # Should italicize *Organization Member* and *Permission Group*
    
    link_format:
      pattern: "/documentation/[user|developer]-articles/[slug]/"
      include_documentation_prefix_for: "articles and guides only"
      non_documentation_pages: "use a full absolute URL (e.g., https://cloudcannon.com/pricing/); never root-relative — basePath prepends /documentation/ and breaks it"
      never_protocol_relative: "a leading // is read as a hostname; use a single leading / for documentation paths"
      examples:
        correct:
          - "/documentation/user-articles/what-is-a-collection/"
          - "/documentation/developer-articles/configure-collections/"
          - "/documentation/developer-guides/okta-sso-saml/"
          - "https://cloudcannon.com/pricing/"  # Non-documentation pages: absolute URL
        incorrect:
          - "/user-articles/what-is-a-collection/"  # Missing /documentation/
          - "/user/articles/what-is-a-collection/"  # Wrong structure
          - "/pricing/"  # Root-relative non-doc link — basePath breaks it to /documentation/pricing/
          - "//documentation/developer-articles/..."  # Protocol-relative — resolves to https://documentation/...
          - "/changelogs/..."  # Don't link to changelogs
      
      acceptable_empty_for:
        - "File formats (HTML, CSS, JavaScript, YAML, JSON, TOML, CSV, etc.)"
        - "External services (GitHub, GitLab, AWS, Azure)"
        - "SSGs (Jekyll, Hugo, Eleventy, etc.)"
        - "DAM providers"
        - "Generic technical terms (API, HTTP, DNS, MIME, CORS, XSS)"
        - "Subscription Plans"
        - "Self-explanatory UI elements"

link_formats:
  internal_articles:
    pattern: "/documentation/[user|developer]-articles/[slug]/"
    syntax: "[Link text](/documentation/...)"
    examples:
      - "/documentation/user-articles/what-is-a-collection/"
      - "/documentation/developer-articles/configure-your-collections/"
  
  internal_guides:
    user_pattern: "/documentation/user-guides/[guide-name]/[page-slug]/"
    developer_pattern: "/documentation/developer-guides/[guide-name]/[page-slug]/"
    syntax: "[Link text](/documentation/...)"
    examples:
      - "/documentation/user-guides/getting-started/create-a-site/"
      - "/documentation/developer-guides/okta-sso-saml/"
  
  non_documentation_pages:
    description: "Pages on cloudcannon.com outside /documentation/ (e.g. the marketing pricing page)"
    syntax: '<a href="https://cloudcannon.com/[path]/">[Link text]</a>'
    rule: "Use a full absolute URL in an HTML anchor; never a root-relative path. basePath prepends /documentation/ to any root-relative link, so /pricing/ breaks as /documentation/pricing/"
    no_new_tab: "Same domain, so omit target=_blank — keep the reader in the same tab"
    examples:
      - '<a href="https://cloudcannon.com/pricing/">Team or Enterprise Plan</a>'

  protocol_relative_links:
    rule: "Never use a leading // — the browser reads the first segment as a hostname (//documentation/... resolves to https://documentation/...). Use a single leading / for documentation paths"

  external_links:
    rule: "Always use HTML anchor tags for external links, never markdown syntax. Always target=_blank. The rel value depends on destination ownership."
    rel_by_destination:
      third_party: "rel='noopener noreferrer' — any destination NOT on a cloudcannon.com domain (github.com, gohugo.io, developer.mozilla.org, docs.imgix.com, forms.gle, etc.). noopener prevents tabnabbing; noreferrer stops the reader's doc URL leaking to the outside site."
      cloudcannon_owned: "rel='noopener' — cloudcannon.com and its subdomains (e.g. community.cloudcannon.com). Keep the referrer so CloudCannon analytics attribute the traffic. NOTE: most cloudcannon.com links stay same-tab (see link_formats.non_documentation_pages); only add target=_blank + rel=noopener when a CloudCannon-owned link must open in a new tab."
    syntax_third_party: '<a href="[url]" target="_blank" rel="noopener noreferrer">[Link text]</a>'
    syntax_cloudcannon_owned: '<a href="https://community.cloudcannon.com/" target="_blank" rel="noopener">[Link text]</a>'
    reason: "Opens in a new tab so users don't lose their place; noopener provides security benefits; noreferrer keeps the reader's doc URL from leaking to third parties"
    correct: '<a href="https://gohugo.io/content-management/multilingual/" target="_blank" rel="noopener noreferrer">built-in multilingual support</a>'
    incorrect:
      - "[built-in multilingual support](https://gohugo.io/content-management/multilingual/)"  # markdown syntax for external link
      - '<a href="https://gohugo.io/content-management/multilingual/" target="_blank" rel="noopener">built-in multilingual support</a>'  # third-party link missing noreferrer

  ui_elements_in_links:
    rule: "Drop italics when a UI element or Core Concept term (e.g. *Organization Member*, *Site*) is used as link text"
    reason: "Link formatting (underline/color) already provides visual distinction; combining italics and links creates visual clutter"
    correct: "[Data Editor](/documentation/user-articles/what-is-the-data-editor/)"
    incorrect: "[*Data Editor*](/documentation/user-articles/what-is-the-data-editor/)"

  cross_link_pointer:
    rule: "When pointing readers to another article inline, use the sentence frame 'please read our documentation on [descriptive phrase]'. The link text is a lowercase descriptive rephrase of the target article's title — NEVER the verbatim title-cased article name, which duplicates the Pagefind result title."
    rephrase_form_by_title_shape: "Choose the rephrase form from the title's grammatical shape, NOT its Diátaxis category. An action-verb (imperative) title takes the gerund rephrase even when the article is categorized Explanation."
    rephrase_by_title_type:
      action_verb_title: "Rephrase the action-verb (imperative) title as a lowercase gerund phrase, whether the article is categorized Instructions or Explanation. 'Rename your Organization' -> [renaming your Organization]; 'Review and merge a Pull Request' -> [reviewing and merging a Pull Request]; the Explanation article 'Share a Site with Site Sharing' -> [sharing a Site with Site Sharing]"
      explanation_what_title: "'What is/are X?' -> [what X is] / [what X are] — lowercase 'what', verb moved to the end"
      explanation_how_title: "'How do/does X <verb>?' -> [how X <verbs>] — lowercase 'how', drop the auxiliary do/does, conjugate the verb to agree with the subject ('How do Partners access their Client Organizations?' -> [how Partners access their Client Organizations]; 'How does billing work in the Partner Program?' -> [how billing works in the Partner Program])"
      explanation_why_title: "'Why <verb> X?' -> [why to <verb> X]"
    action_link_exception: "When a sentence names an action the reader takes and another article, or another section of the same article, gives the instructions, the action itself may be the link instead of a separate 'please read our documentation on [X]' sentence (e.g. 'After you [connect a Custom Domain to your Organization](...), you can [add a subdomain to your Custom Domain](...)'). The link text is the action as the sentence phrases it, lowercase, and must say what the reader will find; a bare verb ('[connect]') is too short. For a section of the same article, link the action in the outcome sentence ('open the *Attach an installation* modal, where you can [attach an installation](#attach-an-installation)'), never a separate 'Continue with the section on [X]' sentence. Use the frame when the sentence doesn't name the action, and for closing 'For more information' pointers. Established usage (25 links across 24 articles). Mirrors STYLE_GUIDE.mdx §1.4.4 (Linking the Action in a Sentence)."
    inline_noun_reference_exception: "When the link is a courtesy hover-to-learn-more on a noun already in the sentence (not a cross-link pointer), use that noun as the link text, capitalized per the CloudCannon term (e.g. [Testing Domain]), not a rephrased title."
    position_decides_not_termhood: "Grammatical position, not whether the target is a CloudCannon term, decides bare-vs-rephrased. A term-named article is still rephrased when it sits in the cross-link frame ([what Custom Permission Groups are], [sharing a Site with Site Sharing] — NOT [Custom Permission Groups] or [Site Sharing]). Use the bare term only when it's the actual noun of the surrounding sentence (e.g. 'anyone in the [Default Permission Groups] can publish')."
    examples:
      correct:
        - "To rename your *Organization*, please read our documentation on [renaming your Organization](/documentation/user-articles/rename-your-organization/)."
        - "For more information, please read our documentation on [what Branch Defaults are](/documentation/developer-articles/what-are-branch-defaults/)."
        - "For more information, please read our documentation on [what Custom Permission Groups are](/documentation/developer-articles/what-are-custom-permission-groups/)."  # CloudCannon term rephrased because it sits in the frame
        - "For more information, read our documentation on [sharing a Site with Site Sharing](/documentation/user-articles/share-a-site-with-site-sharing/)."  # imperative-titled Explanation article -> gerund
      incorrect:
        - "To rename your *Organization*, see [Rename your Organization](/documentation/user-articles/rename-your-organization/)."  # verbatim title-cased name as link text
        - "See [Customize your Organization branding](/documentation/user-articles/customize-your-organization-branding/)."  # verbatim title; also missing the 'please read our documentation on' frame
        - "For more information, please read our documentation on [Custom Permission Groups](/documentation/developer-articles/what-are-custom-permission-groups/)."  # bare term in the frame; rephrase it

renaming_and_removing_content:
  section: "1.4.5"
  rule: "When renaming, moving, or removing an article or guide that was live on `main`, add a 301 redirect in `.cloudcannon/routing.json`. Never leave a stub article behind; delete the old file and handle the redirect in routing.json."
  redirect_required_when:
    - "Renaming an article or guide (the URL slug changes with the filename)"
    - "Moving an article between collections (e.g. developer-articles to user-articles)"
    - "Removing an article entirely (redirect to the closest replacement or the parent section)"
  exception_never_on_main:
    rule: "If an article only ever existed on a branch and was never published to `main`, its URL was never live, so no redirect is needed. Repoint internal links to the new slug and delete the old file."
  chain_existing_redirects: "If an older path already redirects to the old URL, update that entry to point to the new URL as well, so every path resolves in a single hop."
  redirect_entry_shape: '{ "from": "/documentation/user-articles/old-slug/", "to": "/documentation/user-articles/new-slug/", "status": 301 }'

components:
  notice:
    usage: "Tips, important information, permissions, pricing, and deprecation notices"
    types:
      - "info"
      - "important"
      - "permissions"
      - "pricing"
      - "deprecated"
    notice_type_not_in_markdown_export: "Notice.toMarkdown discards info_type and emits a bare blockquote, so the notice type is absent from index.md, llms.txt, and llms-full.txt. The icon div is also data-pagefind-ignore=\"all\", so the type is invisible to search. The notice wording must carry its full meaning standalone — never rely on the type to signal severity, a gate, or deprecation. Mirrors STYLE_GUIDE.mdx §1.5.1."
    syntax: "<comp.Notice info_type=\"[type]\">...</comp.Notice>"
    placement:
      info: "Inline, close to relevant content. Must not be the first element in an article."
      important: "Can be first if the information affects the entire article; otherwise inline."
      deprecated: "Must be first in article, before any other notice or content. Applies to the whole article; do not repeat per section. When an article documents a deprecated method alongside a current one, scope the notice to the method by naming it in the status sentence. Mirrors STYLE_GUIDE.mdx §1.5.1."
      permissions: "Place it where the gate applies. When the permission is required for the whole concept or process the article covers, put it at the top of the article, immediately after front matter, before any body content. When only one section's actions need it, put it at the top of that section, directly under the heading, and leave it out of the start of the article. Always start with bold 'Permissions required' heading. When a pricing notice is also present, the pricing notice comes first and the permissions notice immediately follows it (see pricing_and_permissions_order)."
      pricing: "Always at the top of the article, never in a section-level position. When only part of the feature is gated, the notice still goes at the top and names the gated part (see pricing_notice_content.multiple_gates_form and overview_article_form). Mirrors STYLE_GUIDE.mdx §1.5.1. A Subscription Plan gate always starts with the bold 'Subscription Plan required' heading (see pricing_notice_content.plan_gate_heading). When both a pricing and a permissions notice are present, the pricing notice comes first (see pricing_and_permissions_order)."
      pricing_and_permissions_order: "When an article genuinely needs both a pricing and a permissions notice (it gates on both plan and permission), place the pricing notice first, immediately followed by the permissions notice, before any other content. Pricing comes first because plan availability is the more fundamental gate — a reader on the wrong plan does not need the permission requirements. Mirrors STYLE_GUIDE.mdx §1.5.1."
      notice_order_at_top: "When more than one top-of-article notice is present, the order is deprecated, then the important scope notice (see version_scope_notice), then pricing, then permissions. A destructive-action important notice follows permissions (see destructive_action_notice_stack). Deprecation is the most fundamental gate: a reader who should not adopt a feature does not need its plan availability or permission requirements. Mirrors STYLE_GUIDE.mdx §1.5.1."
      destructive_action_notice_stack: "For a destructive or irreversible action (e.g. deleting an Organization or Site), stack a permissions notice first (who can perform the action), immediately followed by an important notice stating the irreversibility and what is lost, before any other content. The irreversibility warning is a load-bearing caveat the reader must see before acting, so two notices at the top is expected here, not overuse. Mirrors STYLE_GUIDE.mdx §1.5.1."
      version_scope_notice: "When an article applies only to one version, integration or configuration mode (e.g. Unified Configuration, the new GitHub integration), open with an important notice that names what the article applies to and links to the alternative or the upgrade path. It goes before pricing and permissions notices, because a reader on the other version does not need this article's gates. Mirrors STYLE_GUIDE.mdx §1.5.1."
    permissions_notice_length:
      rule: "Keep a permissions notice to one or two sentences. When the page's actions need several permissions, name them in one clause ('with the `X` and `Y` permissions'). A second sentence may add one short condition the reader needs before starting; never add a run of follow-on sentences saying which action needs which permission or where the rule applies. Put per-action detail at the top of the section for that action, as a section-level permissions notice or a sentence. If a permission applies only to some of the page's actions, leave it out of the top notice and state it in those sections, so the top notice doesn't overstate the gate. The Partner form keeps its Custom Permission Groups sentence (see partner_group_in_permissions_notices). Mirrors STYLE_GUIDE.mdx §1.5.1 (permissions, Length)."
      correct:
        - "Members of the *Owners*, *Developers*, and *Partner* [Default Permission Groups](…), or [Custom Permission Groups](…) with the `base-domain:settings:details:write` and `site:settings:hosting:write` permissions, can manage the *Sites* on a *Subdomain* and delete *Subdomains*."
      incorrect:
        - "…with the `base-domain:settings:details:write` permission, can manage the *Sites* on a *Subdomain*. Adding, swapping, or removing a *Site*… also requires the `site:settings:hosting:write` permission for that *Site*. This applies to the *Subdomain* page and the *Custom Domain* page alike."  # per-action conditions belong in the body
    pricing_notice_content:
      scope: "The pricing notice answers 'can I use this?', not only 'which plan is this on'. Use it for any access gate: a Subscription Plan tier, a Private Beta the reader must request access to, or a programme they must belong to. Reserve `important` for caveats about using a feature the reader already has. Mirrors STYLE_GUIDE.mdx §1.5.1."
      non_plan_gate_form: "State the gate and how to get through it. Private Beta: '**This feature is available through a Private Beta.**' followed by what it covers and a support contact. If access is granted per account rather than per Organization, say so. Non-plan gates do not take the plan_gate_heading."
      public_beta_form: "A Public Beta feature is not gated, so its notice is info_type important, not pricing: '**This feature is in Public Beta.**', a blank line, then '[Feature] is available to everyone, but is still in development, so CloudCannon may change it.' Mirrors STYLE_GUIDE.mdx §1.5.1."
      plan_gate_heading:
        rule: "A Subscription Plan pricing notice has two parts: the bold heading '**Subscription Plan required**', a blank line, then a plain (not bold) sentence stating the gate. Mirrors the 'Permissions required' heading on permissions notices. Only the heading is bold (bold_usage). The heading text is not italicized, matching headings_no_italics. Mirrors STYLE_GUIDE.mdx §1.5.1."
        syntax: "<comp.Notice info_type=\"pricing\">\n  **Subscription Plan required**\n\n  This feature is available on our <a href=\"https://cloudcannon.com/pricing/\">Team or Enterprise Plan</a>.\n</comp.Notice>"
      single_feature_form: 'This feature is available on our <a href="https://cloudcannon.com/pricing/">Team or Enterprise Plan</a>. OR *Feature Name* is available on our <a href="https://cloudcannon.com/pricing/">Team or Enterprise Plan</a>. (The sentence after the plan_gate_heading.)'
      multiple_gates_form: "When different parts of a feature are gated on different plans, state each gate in its own sentence."
      overview_article_form: "Name the gated sub-features the article actually discusses; do not list the full set of gated features under the parent"
      examples:
        correct:  # the sentence that follows the plan_gate_heading
          - 'This feature is available on our <a href="https://cloudcannon.com/pricing/">Team or Enterprise Plan</a>.'
          - '*Deploy Previews* are available on our <a href="https://cloudcannon.com/pricing/">Team or Enterprise Plan</a>.'
          - 'Connecting a DAM is available on our <a href="https://cloudcannon.com/pricing/">Standard, Team, or Enterprise Plan</a>. Linking more than one DAM to a *Site* is available on our <a href="https://cloudcannon.com/pricing/">Enterprise Plan</a>.'
          - '*Projects* are available on all *Subscription Plans*. *Site* branching and *Publishing Workflows* are available on our <a href="https://cloudcannon.com/pricing/">Team or Enterprise Plan</a>.'
          - 'The *Pull Requests* tab and *Deploy Previews* settings are available on our <a href="https://cloudcannon.com/pricing/">Team or Enterprise Plan</a>. Other parts of the *Project Browser* are available on all *Subscription Plans*.'
        incorrect:
          - 'Some features are only available on our <a href="https://cloudcannon.com/pricing/">Team or Enterprise Plan</a>.'  # vague — doesn't say which features
          - 'This feature is available on our [Team or Enterprise Plan](https://cloudcannon.com/pricing/).'  # non-doc links must be HTML anchors, not markdown
          - '**This feature is available on our <a href="https://cloudcannon.com/pricing/">Team or Enterprise Plan</a>.**'  # earlier single-bold-sentence form with no heading; add the plan_gate_heading and unbold the sentence
    deprecation_notice_content:
      scope: "The deprecated notice answers 'is this still the right thing to use?'. Use it for any feature CloudCannon has stopped developing. Distinct from `important`, which carries a caveat about a feature that is current, and from `pricing`, which answers whether the reader can access the feature at all. Mirrors STYLE_GUIDE.mdx §1.5.1."
      cloudcannon_position: "Deprecation means the same thing across every feature and is not a per-feature judgement: the feature is maintained, critical bugs are fixed, no new features or further development are planned, and existing Sites relying on the configuration will keep working. State this position; do not hedge about support. The continuity sentence names the Sites, not the configuration: 'Existing *Sites* relying on this configuration will keep working.', never 'Existing configurations keep working.' — what the reader is asking about is whether their Site breaks."
      form: "Three sentences, one job each. (1) Status, in bold: name the feature and state that it is deprecated. (2) What deprecation means: the maintenance position above, plus the deprecation date where known. (3) What to use instead: name the replacement and link to it, or state that there is no replacement."
      standalone_sentences: "Each sentence must stand alone. The bold status sentence is what an AI agent quoting the page out of context is most likely to carry, and the notice type does not survive the Markdown export (see notice_type_not_in_markdown_export)."
      examples:
        correct:
          - '**Visual data bindings are deprecated.**'
          - '**Legacy forms are deprecated.** CloudCannon continues to maintain legacy forms and fix critical bugs, but they receive no new features or further development.'
        incorrect:
          - "This feature has been deprecated. It is highly recommended you update."  # no maintenance position, no named replacement
          - "Since October 2025, this method of visual editing has been deprecated."  # date without the position or the replacement
    general_rules:
      - "A permissions notice for a permission only one section's actions need opens that section instead (see placement.permissions); it does not count toward the one-notice-at-the-start guideline."
      - "Prefer one notice at the start of an article (deprecated, permissions, pricing, or important — never info). Add a second only when the reader needs it before starting. Three cases are expected: (1) pricing then permissions (see pricing_and_permissions_order); (2) permissions then an important irreversibility notice (see destructive_action_notice_stack); (3) an important scope notice before any gate notice (see version_scope_notice). When a deprecated notice is present it precedes all others (see notice_order_at_top)."
      - "Keep notice text concise"
      - "Place pricing notices at the top of the article, never in a section-level position. Readers expect access gates up front."
      - "Don't restate a parent feature's gates in a sub-feature article. If Projects need the Team or Enterprise Plan, an article about a Project sub-feature (Branch Defaults, Deploy Previews) does not carry its own pricing notice for the same gate. The same applies to permissions inherited from a parent feature. Mirrors STYLE_GUIDE.mdx §1.5.1."
  
  docshot:
    usage: "UI screenshots and snippets"
    required_attributes:
      - "docshot_key"
      - "alt"
      - "title"
      - "type"
    types:
      screenshot: "Full viewport screenshots showing the entire CloudCannon interface"
      ui-snippet: "Cropped screenshots of specific UI elements like inputs, buttons, dropdowns, or modals"
    naming: "Hyphenated names describing the page and state (e.g., Site-Settings-Syncing-Connected)"
    caption: "Rendered below every DocShot and DocsImage as the bold title, a middle dot, then the alt text: 'The Site Dashboard · A screenshot of the Site Dashboard shows the Getting Started guide.' The alt half is aria-hidden so screen readers hear the alt once, from the image. Clicking the image or its Expand image button opens an expanded view with zoom controls and the same caption. Mirrors STYLE_GUIDE.mdx §1.5.2 (Caption)."
    alt_text:
      form: "One sentence: 'A screenshot of [subject] shows [what is visible].' Use 'A screenshot of' for ui-snippet crops too; never 'A closeup of', 'Screenshot of', or a bare noun phrase."
      describe_the_image: "Describe what the image actually shows, quoting the exact UI text visible in it, even where it disagrees with the surrounding prose. A mismatched image is fixed by replacing the image or the prose, never by describing the image as the prose expects."
      plain_text: "No Markdown, asterisks, backticks, or double quotes; the alt is shown verbatim in the caption."
      length: "15 to 40 words"
    title:
      form: "Short sentence-case noun phrase, usually starting 'The', no closing period (e.g., 'The Site Dashboard', 'The Add SSL Certificate modal')."
      capitalization: "CloudCannon terms and UI labels keep their own capitalization; a generic word after a UI label (page, modal, button, tab, section, banner, list) stays lowercase: 'The Authentication page', never 'The Authentication Page'."
      distinct_on_page: "Every image on a page has a distinct title. When images show the same screen, name what distinguishes each: 'The Custom Domain page with the Base Domain dropdown open'."
      not_alt: "Never repeat the alt text as the title."
    warranted:
      rule: "A DocShot earns its place where it shows what prose cannot. Required where the reader must locate something whose position is not obvious from its name (a tab inside a settings page, a control inside a modal, a conditionally visible panel), where the page walks through a screen or a multi-step flow, or where the text describes what something displays rather than only naming it."
      not_warranted: "A single named control inside a numbered step ('Click the *Save changes* button'), a concept page with no UI, a configuration or code reference page."
      placeholder: "Where a screenshot is warranted but not yet captured, place a [docshot] placeholder where it belongs and set author_notes.docshots to 'Needs docshots'. A placeholder marks work to do; its absence reads as a decision that no screenshot was needed."
      pairs_with: "The inverse bound is avoid_near_duplicate_docshots — warranted governs too few, that rule governs too many."
    avoid_near_duplicate_docshots:
      rule: "Do not include a DocShot whose only difference from a sibling DocShot is a transient or removed indicator — a loading button label, a removed notification, a cleared warning, or a similar small visual change. Each DocShot must anchor a visually distinct state worth showing on its own."
      avoid:
        - "A 'before update' DocShot followed by an 'after update' DocShot whose only difference is the absence of the *Updates available* notification."
        - "A 'before publish' DocShot followed by an 'after publish' DocShot where the only change is the *Publish* button now reading *Publishing…*."
        - "A conflict-state DocShot followed by a success DocShot whose only difference is the cleared warning *Card*."
      correct: "A 'before' and an 'after' DocShot that show meaningfully different UI — an empty form versus a form with results, or a list before versus after a structural change."
      pairs_with: "The inverse bound is warranted — that rule governs too few screenshots, this one governs too many."
      mirrors: "STYLE_GUIDE.mdx §1.5.2 (Avoid near-duplicate docshots)"

  docsimage:
    usage: "Illustrations, diagrams, conceptual graphics, and external screenshots only. Never for CloudCannon app images — those use comp.DocShot."
    caption_alt_title: "Same caption, alt_text, and title rules as docshot, except the alt opener matches the image: 'A screenshot of' (other services or websites), 'A diagram of', 'An animation of' (GIFs), or 'An illustration of'. Mirrors STYLE_GUIDE.mdx §1.5.4."
    required_attributes:
      - "path"
      - "alt"
      - "title"
      - "type"
    use_for:
      - "Illustrations and diagrams"
      - "Screenshots that are not of the CloudCannon app — external services or live Site pages in a plain browser"
      - "External screenshots (assets/external_screenshots/)"
    never_use_for:
      - "Screenshots of the CloudCannon app (use comp.DocShot instead)"
      - "UI snippets showing CloudCannon interface elements (use comp.DocShot instead)"
      - "Structural diagrams expressible in Mermaid syntax — flowcharts, sequence diagrams, decision trees (use comp.Mermaid instead)"

  mermaid:
    usage: "Structural diagrams whose source can be expressed in Mermaid syntax — flowcharts, sequence diagrams, decision trees, simple architecture sketches. Rendered in the reader's browser at page load via mermaid.js."
    required_attributes:
      - "chart (Mermaid source as a template literal)"
      - "alt (full sentence describing the diagram for screen readers, no-JS readers, and Pagefind)"
    optional_attributes:
      - "caption (visible caption rendered below the diagram)"
    syntax: "<comp.Mermaid alt=\"...\" chart={`graph LR\\n  A --> B\\n`} />"
    use_for:
      - "Flowcharts, branching diagrams, publish workflows"
      - "Sequence diagrams (API calls, event flows)"
      - "Small state machines, decision trees, or relationship graphs"
    never_use_for:
      - "Screenshots of the CloudCannon app (use comp.DocShot instead)"
      - "Photographs, illustrations, or graphics that are not structural (use comp.DocsImage instead)"
      - "Diagrams large enough that the source becomes harder to read than a hand-drawn image"
    runtime:
      render_location: "Client-side in the reader's browser."
      script_loading: "An inline detector script in the base layout (_includes/layouts/base.tsx) lazy-imports mermaid.esm.min.mjs and svg-pan-zoom from pinned jsDelivr URLs only when document.querySelector('pre.mermaid') matches. Non-diagram pages do not fetch either library."
      pan_zoom: "On the page the rendered SVG is fitted to its frame with no pan or zoom, and an Expand diagram button sits in a strip at the bottom of the frame. Clicking the diagram or the button opens a modal that renders a fresh copy of the diagram and attaches svg-pan-zoom with fit/center, drag-to-pan, mouse-wheel zoom, and zoom out, zoom in, reset, and Close buttons. The expand control is rebuilt after every theme-triggered re-render, and a theme change closes the modal."
      theme: "Theme follows document.documentElement.dataset.pfTheme; the script subscribes to MutationObserver on data-pf-theme and re-runs mermaid.initialize + mermaid.run when the reader toggles theme."
      loader: "A spinner + 'Rendering diagram…' label is visible during render; CSS swaps to the rendered SVG once mermaid sets data-processed=true on the pre element."
      noscript_fallback: "When JavaScript is disabled, the raw chart source and the loader are hidden via an inlined <style> in the <noscript> block, and the alt text is shown in italics."
      pagefind: "The toMarkdown export emits '_[Diagram: {caption || alt}]_' so Pagefind indexes the alt/caption surface."

  multicodeblock:
    usage: "Configuration examples with YAML/JSON translation"
    required_attributes:
      - "language"
      - "translate_into"
      - "source"
    annotation_marker: "___NUMBER___"
    annotation_example: "_inputs___1___:"
    use_cases:
      - "CloudCannon configuration files"
      - "Input configuration examples"
      - "Any config users can write in YAML or JSON"
  
  codeblock:
    usage: "File content examples in a single format"
    required_attributes:
      - "language"
      - "source"
    annotation_markers:
      html: "<!--NUMBER-->"
      javascript_typescript_astro_css: "/*NUMBER*/"
      shell_python_ruby: "#NUMBER"
    annotation_marker_rule: "Marker must match the language's comment syntax so Prism produces a .token.comment span, which the annotation processor converts to a colored square. Never place markers inside a tag's attribute list."
    annotation_examples:
      html: "<div class=\"hero\"> <!--1-->"
      javascript: "import './styles.css'; /*1*/"
      shell: "npm install rosey #1"
    use_cases:
      - "HTML files"
      - "Markdown files"
      - "JavaScript files"
      - "Any single-format file content"
  
  annotation:
    usage: "Numbered tie-ins from prose to specific lines in code examples"
    placement: "Inside the </comp.CodeBlock> closing tag, after the closing code fence — not after the closing tag"
    numbering: "Sequential starting from 1"
    length: "1-2 sentences (concise); reference the marker, not the whole tutorial"
    prose_before_code: "Body text before the block explains purpose, parameters, returns, and relationships; readers should not depend on annotations alone"
    syntax: "<comp.Annotation number=\"N\">Explanation</comp.Annotation>"
    inline_code: "Surround annotation text with blank lines so MDX processes it as markdown, enabling backtick inline code. Without blank lines, backticks appear as literal characters."
    inline_code_example: "<comp.Annotation number=\"1\">\n\nTranslates the `alt` attribute using the key `hero.image-alt`.\n\n</comp.Annotation>"
    note: "Used with both MultiCodeBlock and CodeBlock components"
  
  optionstable:
    usage: "List hand-authored API options, method parameters, or configuration keys that are not sourced from the CloudCannon schema, with their types and descriptions. For schema-sourced keys, use referencedatatable instead."
    required_attributes:
      - "label (on each OptionsRow)"
      - "type_markdown (on each OptionsRow)"
    optional_attributes:
      - "required (on each OptionsRow; boolean, renders a red Required pill next to the label)"
    syntax: "<comp.OptionsTable>\n  <comp.OptionsRow label=\"option_name\" type_markdown=\"`string`\">\n    Description.\n  </comp.OptionsRow>\n</comp.OptionsTable>"
    rules:
      - "Use instead of markdown pipe tables for all reference content"
      - "type_markdown accepts string, boolean, Object, Array, or other type names"
      - "Inner content of each row supports markdown"
      - "Do not use for CloudCannon configuration keys covered by the schema — use referencedatatable instead"
    never_use_markdown_tables: true

  referencedatatable:
    usage: "Display a curated list of CloudCannon configuration keys pulled from the schema. Definitions, types, badges, and examples are sourced automatically — do not duplicate them in the article."
    required_attributes:
      - "section (on each ReferenceDataRow)"
      - "ref_key (on each ReferenceDataRow)"
    syntax: "<comp.ReferenceDataTable>\n  <comp.ReferenceDataRow section=\"type.Configuration\" ref_key=\"type._inputs.*.options.required\" />\n  <comp.ReferenceDataRow section=\"type.Configuration\" ref_key=\"type._inputs.*.options.values\" />\n</comp.ReferenceDataTable>"
    valid_sections:
      - "type.Configuration — CloudCannon Configuration File keys"
      - "type.Routing — Routing keys"
      - "type.InitialSiteSettings — Initial Site Settings keys"
    ref_key_format: "type.{full_key} — e.g. type._inputs.*.options.required; variant suffixes use parentheses: type._inputs.*.options.empty_type(text)"
    optional_attributes:
      - "display_label (on each ReferenceDataRow) — overrides the rendered label. Use it when the auto-generated two-segment label does not reflect the key's position in context, e.g. type.timezone used inside an object should read options.timezone, and type._inputs.*.options.pattern_flags.dot_all should read options.pattern_flags.dot_all."
    rules:
      - "Order rows alphabetically by rendered label: display_label if set, otherwise the auto-generated label (the last two segments of ref_key, with * and type-hint segments stripped). Mirrors STYLE_GUIDE.mdx §1.5.8."
      - "Article tables are intentionally curated — it is acceptable to omit keys; the reference section is the exhaustive source"
      - "Do not include deprecated keys — they are documented in the reference section with the deprecation notice and recommended alternative"
      - "When a parent key links to a reference page that fully documents its children, prefer listing only the parent"
      - "Do not mix comp.OptionsTable and comp.ReferenceDataTable in the same table"

  glossaryterm:
    usage: "Inline glossary tooltip for terms with a glossary entry"
    required_attributes:
      - "term"
    syntax: "<comp.GlossaryTerm term=\"/user/glossary/[letter]/[term].yml\">Display Text</comp.GlossaryTerm>"
    rules:
      - "Use on first mention of a term in an article's body prose only"
      - "Term must have a corresponding YML file in user/glossary/"
      - "Replaces markdown links on first use — do not combine with markdown links"
      - "Subsequent mentions: use italics ONLY if the term is on the italicization_rules list (e.g. *Organization*, *Hosting Bandwidth*, *Overage*). A general concept that has a glossary entry but is NOT an italicised CloudCannon term stays in plain text after the first-mention comp.GlossaryTerm."
      - "Display text can differ from glossary_term_name (plurals, derived forms)"
      - "Never replace an existing markdown link with a glossary term — if text is already a link, leave it as a link"

validation_rules:
  check_for:
    - "markdown_tables_used_instead_of_optionstable"
    - "passive_voice"
    - "gerund_subject (an action as the subject of a sentence about what the reader needs, can do, or must do; see voice_and_tense.reader_as_subject)"
    - "mixed_paragraph (a paragraph that buries the reader's condition, or ends with a different action; see voice_and_tense.paragraph_order)"
    - "repeated_fact (a cause, fix, outcome, or route stated in more than one place outside a standalone procedure or a fact a section needs to stand alone, prose that re-explains on-screen text, or an action with no outcome; see voice_and_tense.state_once)"
    - "noun_negation ('needs no', 'has no', 'requires no' in prose; see voice_and_tense.negate_the_verb)"
    - "missing_alt_text"
    - "broken_internal_links"
    - "markdown_syntax_used_for_external_links"
    - "inconsistent_terminology"
    - "missing_oxford_commas"
    - "incorrect_capitalization"
    - "non_italicized_ui_elements"
    - "interaction_missing_control_type (a bare 'Click *X*' with no control-type descriptor like button/link/icon/tab/field)"
    - "partial_ui_label_quote (an italicised label quoting only the fixed part of an interpolated control label, e.g. *Select* for a button that reads 'Select Standard'; use the bracketed placeholder form *Select [Plan Name]*)"
    - "bold_used_for_emphasis (bold outside Notice headings, **Term** — definition lists, and ***Label* control type** — explanation lists; use *italics* for UI/terms, Notice components for emphasis)"
    - "glossary_links_wrong_format"
    - "changelog_fixes_present_tense"
    - "instructions_without_numbered_steps"
    - "instructions_missing_lead_in_sentence"
    - "explanation_without_opening_definition"
    - "plain_code_blocks_instead_of_components"
    - "trailing_prepositions"
    - "repeated_action_verbs_in_consecutive_steps"
    - "instructions_missing_final_outcome_sentence"
    - "docshot_missing_title_attribute"
    - "images_interrupting_ordered_lists"
    - "code_blocks_interrupting_ordered_lists"
    - "docshot_before_outcome_sentence (a DocShot/screenshot placed between the last step and the outcome sentence; order must be steps -> outcome sentence -> DocShot)"
    - "code_example_explanations_only_in_annotations"
    - "explanatory_prose_inside_numbered_instruction_steps"
    - "bare_editor_word_ambiguous_context"
    - "vague_interface_reference (the phrase 'the interface' standing in for a named CloudCannon surface)"
    - "switcher_naming_a_named_element (calling the Organization/client Context Menu a 'switcher'; 'locale switcher' is exempt)"
    - "offers_for_configured_availability (an editor, input, or toolbar said to 'offer' something that configuration controls; write 'configured with')"
    - "guide_page_closing_cta_to_sibling_page"
    - "guide_page_related_articles_not_null"
    - "ui_elements_in_links_no_italics"
    - "related_articles_multiple_pages_from_same_guide"
    - "impersonal_action_sentences (e.g. 'X fixes this' instead of 'You can fix this by X')"
    - "system_focused_feature_description_in_explanation (in explanation articles and 'What is...' guide pages, prefer experiential language — what the user sees and can do — over internal mechanics descriptions)"
    - "vague_shorthand_references (e.g. 'This step covers both' without spelling out the referents)"
    - "settings_destination_wrong_noun (Org Settings destinations called 'sections' instead of 'pages'; Project Settings destinations called 'pages' instead of 'sections'; the People page's Members/Groups/Guests tabs mislabeled as pages or sections)"
    - "permissions_notice_over_two_sentences (a run of follow-on sentences of per-action permission conditions; name all permissions in one clause and move per-action detail to the body)"
    - "pricing_notice_missing_plan_heading (a Subscription Plan pricing notice without the bold 'Subscription Plan required' heading, or with the gate sentence still in bold)"
    - "unprompted_negative (a 'you don't need…' or 'this doesn't…' statement that corrects no assumption the reader of that page has a reason to hold; see voice_and_tense.unprompted_negatives)"
  
  ignore:
    - "Passive voice in: changelog features, technical descriptions"
    - "Missing periods in: list fragments, single-word items"
    - "code_blocks_interrupting_ordered_lists when the block follows the final step of a complete ordered list and no numbered item follows the block (after_last_step pattern; see STYLE_GUIDE.mdx §2.3.5 Numbered Lists for Steps)"

accessibility_requirements:
  alt_text: "required_for_all_images"
  heading_hierarchy: "no_skipped_levels"
  link_text: "descriptive_not_generic"
  color_dependence: "never_sole_indicator"
  language: "simple_and_clear"
  date_format: "YYYY-MM-DD or spelled out"
```
