---
title: Table of Contents
description: Organizing various blog entries by common themes
---
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/4/4b/Long_Room_Interior%2C_Trinity_College_Dublin%2C_Ireland_-_Diliff.jpg/3840px-Long_Room_Interior%2C_Trinity_College_Dublin%2C_Ireland_-_Diliff.jpg" alt="Trinity College Library" title="Image Source: https://commons.wikimedia.org/wiki/File:Long_Room_Interior,_Trinity_College_Dublin,_Ireland_-_Diliff.jpg" width = "50%" align="center" style="padding-right: 20px;">

# Introduction
I began this blog in earnest as a retirement project in the fall of 2023. The blog's [home page](https://jhumelsine.github.io/) lists the entries chronologically from newest to oldest. Blog entries are often part of a series focused upon a theme. The first blog entry of a series is usually an introduction to the series and acts as a landing page to the other blogs in the series. There are crossover reference links to other blog entries as well. 

Beyond chronology and series structure, there is a deeper organizing principle at work.
Just as a library organizes books to make this accessible, as seen in the Trinity College Library above, this meta-blog entry organizes the themes of my blog entries making them more accessible.

This page is a curated collection of essays, examples, and experiments on **software design, testing, and architecture**, written from the perspective of a retired software engineer with decades of industry experience.

The focus here is on **durable ideas**: design patterns, abstractions, tradeoffs, and mental models that hold up across languages, frameworks, and architectural fashions. Many entries are intentionally long and exploratory. They are meant to be read slowly, revisited, and occasionally argued with.

This is not a framework tutorial site, and it is not a stream of short-form commentary. Most articles aim to answer questions like _Why does this pattern exist?, What problem is it actually solving?,_ and _Where do people get confused when applying it in real systems?_

Think of this site less as a blog and more as a **living technical notebook**—one that continues to evolve as ideas are tested, refined, and sometimes reconsidered.

__NOTE:__ This page will be updated as new blog entries are added to existing themes and new themes are introduced.

## How to Use This Page
This page serves as an **index and entry point** into the material on the site. You do not need to read it from top to bottom.

### Ways to Navigate
* **Browse by topic** if you are exploring or refreshing a concept
* **Jump directly to an article** if you arrived here from search
* **Return to specific entries** as reference material while working

Many articles are designed to support **non-linear reading**. If a post includes a table of contents or reader’s guide, it is intentional—use it.

### What to Expect from Articles
* Explanations favor _conceptual clarity_ over brevity
* Code examples are illustrative, not copy-paste recipes
* Some posts revisit the same idea from different angles

This repetition is deliberate. Important ideas tend to reappear as systems grow more complex.

### Interactive Notebooks

Some articles link to [**Interactive AI Notebooks**](#interactive-ai-notebooks-google-notebooklm) that expand on the written material. These are optional, but they often explore edge cases, alternate implementations, or “what if?” scenarios that don’t fit cleanly into a static article.

### A Note on Depth
Not every section will be relevant to every reader. Skipping ahead, skimming, or reading selectively is expected. The goal is not to finish pages, but to **build understanding over time**.

* **New readers**: Start with [Design Pattern Foundations](#design-pattern-foundations) or [Abstraction](#abstraction).
* **Practicing engineers**: Jump directly to [Essential Design Patterns](#essential-design-patterns), [Automated Testing](#automated-testing), or [Hexagonal Architecture](#hexagonal-architecture).
* **Advanced readers**: Explore [Composable Design Patterns](#composable-design-patterns), [Interpreter](#interpreter-design-pattern), or [Working Effectively with Legacy Code](https://jhumelsine.github.io/2025/03/24/legacy-code.html).
* **Readers looking for wisdom, inspiration and a few laughs**: Try [Bumper Sticker Computer Science and Software Engineering](https://jhumelsine.github.io/2023/12/15/bumper-sticker-computer-science-software-engineering.html) and [Cautionary Tales and Principle of Least Astonishment](#cautionary-tales-and-principle-of-least-astonishment)

# Table of Contents
* [Core Concepts](#core-concepts)
    * [Software Engineering](#software-engineering)
        * [SE Miscellaneous](#se-miscellaneous)
    * [Abstraction](#abstraction)
    * [Design Pattern Foundations](#design-pattern-foundations)
* [Design Patterns and Architecture](#design-patterns-and-architecture)
    * [Essential Design Patterns](#essential-design-patterns)
    * [Creational Design Patterns](#creational-design-patterns)
    * [Composable Design Patterns](#composable-design-patterns) 
    * [Hexagonal Architecture](#hexagonal-architecture)
* [Quality and Testing](#quality-and-testing)
    * [Automated Testing](#automated-testing)
* [AI and Emerging Topics](#ai-and-emerging-topics)
  * [Large Language Models and Generative AI](#large-language-models-and-generative-ai)
  * [AI and Coding](#ai-and-coding)
  * [Interactive AI Notebooks](#interactive-ai-notebooks-google-notebooklm)
* [Experience and Reflection](#experience-and-reflection)
    * [True Stories](#true-stories)
    * [Cautionary Tales and Principle of Least Astonishment](#cautionary-tales-and-principle-of-least-astonishment)
* [Career Path](#career-path)
    * [Retirement](#retirement)
* [Reference](#reference)
    * [Complete Code Demos](#complete-code-demos)
    * [Blog Statistics](#statistics)

# Core Concepts
## Software Engineering
A degree in Computer Science has been the initial exposure to software for many developers; however, Computer Science is not the same as Software Engineering.

### SE Miscellaneous
* [Bumper Sticker Computer Science and Software Engineering](https://jhumelsine.github.io/2023/12/15/bumper-sticker-computer-science-software-engineering.html) - This is my favorite entry.
* [My Design Process](https://jhumelsine.github.io/2024/05/28/design-process.html) - Everyone has their own way to approach design problems. This entry describes mine.
* [A House Divided Against Itself Will Not Stand](https://jhumelsine.github.io/2025/03/07/house-divided.html) - Where I resolve an inconsistency between my Design Process and Test-Driven Design blog entries

## Abstraction
Abstraction is a core software engineering concept, and it's more challenging to describe abstraction concretely than I originally thought.

* [What is Abstraction?](https://jhumelsine.github.io/2024/10/30/abstraction.html) - An introduction to Abstraction
* [Cohesion and Coupling](https://jhumelsine.github.io/2024/11/07/cohesion-coupling.html) - My first attempt to describe Cohesion and Coupling
* [Cohesion and Coupling - Take 2](https://jhumelsine.github.io/2024/11/22/coupling-and-cohesion-2.html) - My second attempt to describe Cohesion and Coupling
* [What is Cohesive Construction?](https://jhumelsine.github.io/2024/11/27/abstraction-cohesion.html) - How to configure cohesive abstractions consistently
* [Getting the Right Abstraction is Hard](https://jhumelsine.github.io/2023/09/22/right-abstraction-is-hard.html) - How I adjusted the abstraction in a design I inherited

See: [Abstraction Interactive Interactive AI Notebook](https://notebooklm.google.com/notebook/94884f00-c719-471f-87f6-9225b67922be?_gl=1*1dhb7x1*_ga*NjM2MjkwMzI5LjE3NDg1MzE4MjM.*_ga_W0LDH41ZCB*czE3NDk1NjA5MjQkbzUkZzEkdDE3NDk1NjEzMjQkajYwJGwwJGgw)

## Design Pattern Foundations
Design Patterns changed how I approach software. This section argues that every Software Engineer would benefit from having some degree of competence and comfort with design patterns.

Design Patterns are not technically challenging, but they do require a slight paradigm shift in thinking. These blog entries lay some foundations toward that shift in thinking.

* [Are you a cook or a chef?](https://jhumelsine.github.io/2023/08/21/knock-knock-whos-there.html) - Are you following the recipe or creating something new?
* [Rules of the Game](https://jhumelsine.github.io/2023/08/24/its-your-move.html) - Do you know more than just the rules of the game? Do you know strategy and tactics to win the game?
* [Problem Solvers](https://jhumelsine.github.io/2023/08/26/problem-solvers.html) - We solve problems, usually in the form of code
* [Design Patterns are Everywhere](https://jhumelsine.github.io/2023/08/28/wheels.html) - Design Patterns are not limited to Software Engineering. They are ubiquitous in most domains.
* [Toolbox](https://jhumelsine.github.io/2023/08/29/toolbox.html) - Design Patterns are tools in your toolbox. Like most tools, we have mastered them when we not only know when to use them, but when not to use them.
* [Parts is Parts](https://jhumelsine.github.io/2023/09/01/parts-is-parts.html) - Most Object-Oriented Design Patterns are different combinations of the same set of OO constructs
* [Design Pattern Principles](https://jhumelsine.github.io/2023/09/06/design-pattern-principles.html) - There are only two Design Pattern Principles. Understanding them will help in understanding the underlying structures that reappear in Design Patterns.

See: [Design Pattern Foundations Interactive AI Notebook](https://notebooklm.google.com/notebook/ec8ed593-cd93-4a65-8615-2233bef3d910?_gl=1*u5eebw*_ga*NjM2MjkwMzI5LjE3NDg1MzE4MjM.*_ga_W0LDH41ZCB*czE3NDk1NjA5MjQkbzUkZzAkdDE3NDk1NjA5MjQkajYwJGwwJGgw)

# Design Patterns and Architecture
Patterns are grouped in cohesive groups, often as a series where the next pattern builds upon the previous one. They are not grouped by a rigid taxonomy. Some patterns naturally belong in more than one category, since the cohesive groups don't have strict boundaries, and there's some degree of overlap.

## Essential Design Patterns
The Seven [Essential Design Patterns](https://jhumelsine.github.io/2023/09/07/essential-design-patterns.html) are the design patterns that will be used repeatedly in designs. They are the hammer and screwdriver of a software developers design pattern toolbox.

* [Command](https://jhumelsine.github.io/2023/09/18/command-design-pattern.html) - Objectify a function so that it becomes a first-class citizen in an Object-Oriented paradigm
* [Strategy](https://jhumelsine.github.io/2023/09/21/strategy-design-pattern.html) - A variant of Command with multiple implementations for an interface
* [Template Method](https://jhumelsine.github.io/2023/09/26/template-method-design-pattern.html) - Similar to Strategy, except the interface is replaced with an abstract base class, which houses the implementation for common behavior that applies in all cases.
* [Adapter](https://jhumelsine.github.io/2023/09/29/adapter-design-pattern.html) - A translation helper class that allows other classes to interact indirectly when they cannot interact directly due to different protocols and/or method signatures.
* [Façade](https://jhumelsine.github.io/2023/10/03/facade-design-pattern.html) - Similar to Adapter in concept, but rather than performing basic translation, it shields the client application of its dependency upon a particularly nasty or complex class or set of classes
* [Factory](https://jhumelsine.github.io/2023/10/07/factory-design-patterns.html) - Allows an application to acquire an object reference without knowing class type and without having to call a `new()` constructor directly
* [Dependency Injection](https://jhumelsine.github.io/2023/10/09/dependency-injection-design-pattern.html) - Removes all dependency resolution from an application by transferring that responsibility to another entity whose sole responsibility is to configure and resolve object references for the application

See: [Essential Design Patterns Interactive AI Notebook](https://notebooklm.google.com/notebook/a4db6342-c117-4664-b0ed-1aa79d720db7?_gl=1*1dhb7x1*_ga*NjM2MjkwMzI5LjE3NDg1MzE4MjM.*_ga_W0LDH41ZCB*czE3NDk1NjA5MjQkbzUkZzEkdDE3NDk1NjEzMjQkajYwJGwwJGgw)

## Creational Design Patterns
The [Creational Design Patterns](https://jhumelsine.github.io/2025/07/18/creational-design-patterns.html) define techniques to acquire objects while encapsulating the object's concrete class type. They also provide object management techniques when a new object is not always needed.

* [Factory](https://jhumelsine.github.io/2023/10/07/factory-design-patterns.html) – Allows an application to acquire an object reference without knowing class type and without having to call a `new()` constructor directly
* [Abstract Factory](https://jhumelsine.github.io/2025/07/30/abstract-factory.html) – Applications often have multiple dependencies often resolved via a Factory. It's critical for these factory dependencies to be consistent within their environment. For example, resolving dependencies with some factories producing production references while other factories produce test references could lead to disaster. Abstract Factory helps ensure that a set of factories return consistent dependency references.
* [Builder](https://jhumelsine.github.io/2025/08/08/builder-introduction.html) – Creates, assembles and returns a set of cohesive objects based upon a plan much like a blueprint. Builder is often used with [Composable Design Patterns](https://jhumelsine.github.io/2024/01/03/composable-design-patterns-basic-concepts.html) to create and assemble the objects in the composition. The Builder pattern supports abstraction as well since different concrete Builders can resolve the abstraction within the same design allowing them to create and assemble different concrete instances of the same structure.
* [Singleton](https://jhumelsine.github.io/2025/10/31/singleton.html) – Ensures that __only__ one object is created for a class type
* [Flyweight](https://jhumelsine.github.io/2025/11/14/flyweight.html) (Also Known As _Multiton_) – Ensures that only one instance of an object will be created for a given set of intrinsic attributes
* [Object Pool](https://jhumelsine.github.io/2025/11/28/object-pool.html) – Objects are created at start up and lent to the caller when requested, much like borrowing books from a public library
* [Prototype](https://jhumelsine.github.io/2025/12/23/prototype.html) – Acquires a new object instance from an existing object instance
* [Dependency Injection](https://jhumelsine.github.io/2023/10/09/dependency-injection-design-pattern.html) – Removes all dependency resolution from an application by transferring that responsibility to another entity whose sole responsibility is to configure and resolve object references for the application

See: [Creational Design Patterns Interactive AI Notebook](https://notebooklm.google.com/notebook/8453e55f-55b0-4995-9ca2-5eaca6eef48c)

## Composable Design Patterns
The [Composable Design Patterns](https://jhumelsine.github.io/2024/01/03/composable-design-patterns-basic-concepts.html) focus upon behavior emerging from the composition of objects and their interaction in a structured formation rather than implemented within an individual class.

* [Proxy](https://jhumelsine.github.io/2024/02/01/proxy-design-pattern.html) - Place administrative wrapper objects around objects often to help manage their complexity or resources
* [Decorator](https://jhumelsine.github.io/2024/02/08/decorator-design-pattern.html) - Layer additional behaviors upon a core feature via a list of linked wrapper objects
* [Chain of Responsibility](https://jhumelsine.github.io/2024/02/20/chain-of-responsibility-design-pattern.html) - Delegate a request through a linked chain of handlers until one of the handlers can complete the request
* [Composite](https://jhumelsine.github.io/2024/02/27/composite-design-pattern.html) - Configure behavior emerging from a group of snippet behavior objects organized in a tree structure
* [Specification](https://jhumelsine.github.io/2024/03/06/specification-design-pattern.html) – Allow a Client to select or filter objects with specific attribute property values as specified by the Client
* [Interpreter](https://jhumelsine.github.io/2024/03/12/interpreter-design-pattern-introduction.html) – Given a language, define a representation for its grammar along with an interpreter that uses the representation to interpret sentences in the language. This pattern will require several blog entries.

See: [Composable Design Patterns Interactive AI Notebook](https://notebooklm.google.com/notebook/bc19b872-144e-4218-8622-023e963becdf?_gl=1*1dhb7x1*_ga*NjM2MjkwMzI5LjE3NDg1MzE4MjM.*_ga_W0LDH41ZCB*czE3NDk1NjA5MjQkbzUkZzEkdDE3NDk1NjEzMjQkajYwJGwwJGgw)

### Interpreter Design Pattern
The [Interpreter](https://jhumelsine.github.io/2024/03/12/interpreter-design-pattern-introduction.html) required its own series.
It moves from language theory to production through a single evolving example.

Interpreter allows software developers to design and implement their own Domain-Specific Languages (DSLs). Interpreter is not just the pinnacle of Composable Design Patterns, but it shares the top spot of all design patterns along with the Visitor Design Pattern.

Interpreter is not a difficult pattern to design or implement, but it's a difficult pattern to comprehend. Interpreter required multiple blog entries to do it justice. 

* [Interpreter](https://jhumelsine.github.io/2024/03/12/interpreter-design-pattern-introduction.html) - Introduction and overview
* [Domain-Specific Languages](https://jhumelsine.github.io/2024/03/18/interpreter-design-pattern-dsls.html) - Domain-Specific Languages solve domain-specific problems succinctly
* [Programming Language Grammars](https://jhumelsine.github.io/2024/04/02/interpreter-design-pattern-grammars.html) - Grammars define the structure rules for natural and programming languages, including Domain-Specific Languages
* [Grammars to Design](https://jhumelsine.github.io/2024/04/07/interpreter-design-pattern-design.html) - The Interpreter Design emerges from the Grammar
* [Design to Implementation](https://jhumelsine.github.io/2024/04/17/interpreter-design-pattern-implementation.html) - Implementing the Interpreter Design Pattern based upon a Design.
* [Scanners and Parsers, Theory and Practice](https://jhumelsine.github.io/2024/04/25/interpreter-design-pattern-parser.html) - The basics of Scanner and Parser theory and practice
* [Scanners and Parsers, Implementation: Rational Expression Implementation Example Completed](https://jhumelsine.github.io/2024/04/30/interpreter-design-pattern-parser-implementation.html) - Implementing the Scanner and Parser for the Rational Expression Evaluator DSL Use Case
* [Interpreter Design Pattern – Production Example: My Experience Using Interpreter on a Work Project](https://jhumelsine.github.io/2024/05/14/interpreter-design-pattern-production.html) - My Experience Using Interpreter on a Work Project

See: [Interpreter Design Pattern Interactive AI Notebook](https://notebooklm.google.com/notebook/452441d7-f9d9-4a31-9084-a02621271099?_gl=1*1dhb7x1*_ga*NjM2MjkwMzI5LjE3NDg1MzE4MjM.*_ga_W0LDH41ZCB*czE3NDk1NjA5MjQkbzUkZzEkdDE3NDk1NjEzMjQkajYwJGwwJGgw)

## Hexagonal Architecture
The [Hexagonal Architecture (AKA Ports and Adapters)](https://jhumelsine.github.io/2023/10/24/hexagonal-architecture-introduction.html) is a design that all software developers should know.
It showcases how different [Essential Design Patterns](#design-patterns) can work as a cohesive design.

* [Hexagonal Architecture Introduction](https://jhumelsine.github.io/2023/10/24/hexagonal-architecture-introduction.html)  - Introduces Hexagonal Architecture
* [Hexagonal Architecture - Structure](https://jhumelsine.github.io/2023/10/28/hexagonal-architecture-structure.html) - This describes the structure of the Hexagonal Architecture design, and how it's really a pattern of design patterns
* [Hexagonal Architecture - Why it works](https://jhumelsine.github.io/2023/11/03/hexagonal-architecture-dependencies-knowledge.html) - This describes why I feel that the Hexagonal Architecture design works so well. It's based upon dependency and knowledge management. Dependency and knowledge management applies to all OO based designs, and not just within the context of Hexagonal Architecture.
* [Hexagonal Architecture - How it compares and contrasts with Clean Architecture](https://jhumelsine.github.io/2023/11/13/hexagonal-architecture-clean-architecture.html) - The two designs are mostly the same, but there are some differences worth pointing out
* [Hexagonal Architecture - Adapter Flexibility](https://jhumelsine.github.io/2023/11/30/hexagonal-architecture-adapter-flexibility.html) - We have quite a bit of flexibility with this design in the Adapter layer

See: [Hexagonal Architecture Interactive AI Notebook](https://notebooklm.google.com/notebook/224c31b5-fac9-441a-9886-8ed071bf1d52?_gl=1*1dhb7x1*_ga*NjM2MjkwMzI5LjE3NDg1MzE4MjM.*_ga_W0LDH41ZCB*czE3NDk1NjA5MjQkbzUkZzEkdDE3NDk1NjEzMjQkajYwJGwwJGgw)

# Quality and Testing
## Automated Testing
I didn't appreciate automated testing until late in my career. My automated testing series begins with my [Conversion](https://jhumelsine.github.io/2024/06/07/unit-test-convert.html) from automated testing non-believer to almost a zealot. The series grew larger than I originally imagined. I ended up writing a short book on the topic.

Here is the complete Automated Test series:
* [The Conversion of a Unit Test Denier or … How I Learned to Stop Worrying and Love Unit Testing](https://jhumelsine.github.io/2024/06/07/unit-test-convert.html) - This is a summary of my journey from avoidance to introduction to acceptance and advocate of automated testing
* [Attributes of Effective Unit Tests](https://jhumelsine.github.io/2024/06/14/unit-test-attributes.html) - Unit Test properties that make them more useful than not
* [Basic Elements of Automated Unit Tests](https://jhumelsine.github.io/2024/06/23/unit-test-elements.html) - Elevating automated tests to first-class citizen status
* [Test Doubles](https://jhumelsine.github.io/2024/07/02/test-doubles.html) - Emulate dependencies without depending upon dependencies
* [Suril, the Semaphore and Me](https://jhumelsine.github.io/2024/07/08/suril-semaphore.html) - When the theory became practice for me
* [Test-Driven Development - Writing Tests Before the Implementation](https://jhumelsine.github.io/2024/07/15/tdd.html) - I know it sounds completely backwards, but please give it some consideration
* [Yuri, the Programming Assignment and Me](https://jhumelsine.github.io/2024/07/22/yuri-evaluator.html) - My evening introducing [Test-Driven Development](https://jhumelsine.github.io/2024/07/15/tdd.html) to a young Computer Science student
* [Be On Your Best Behavior](https://jhumelsine.github.io/2024/08/08/bdd.html) - Test-Driven Development: How to create tests. Behavior-Driven Development: What tests to create.
* [What is Behavior in Behavior-Driven Development](https://jhumelsine.github.io/2024/08/20/behavior.html) - More details about the nature of behavior
* [Testing Benefits](https://jhumelsine.github.io/2024/08/30/test-benefits.html) - Spoiler Alert – It’s not really about testing the code
* [Testing Concerns](https://jhumelsine.github.io/2024/09/08/test-concerns.html) - Test concerns may be a result of previous bad test experiences; there are ways to accommodate them
* [A House Divided Against Itself Will Not Stand](https://jhumelsine.github.io/2025/03/07/house-divided.html) - Resolving the conflict between [My Design Process](https://jhumelsine.github.io/2024/05/28/design-process.html) and [Test-Driven Development](https://jhumelsine.github.io/2024/07/15/tdd.html#test-driven-development) blog entries
* [Working Effectively with Legacy Code](https://jhumelsine.github.io/2025/03/24/legacy-code.html) - How to leverage automated test techniques when working with Legacy Code
* [How do you know if your test code is really testing your code?](https://jhumelsine.github.io/2025/03/28/mutation-testing.html) - How Mutation Testing can help test your test suite
* [Approval Testing - A Test Strategy for those who are reluctant to try Test-Driven Development](https://jhumelsine.github.io/2025/04/02/approval-testing.html) - A testing strategy that's in the intersection of Unit Testing and Characterization Testing
* [Mastering Time in Software Testing - Strategies for Temporal Behavior Verification](https://jhumelsine.github.io/2025/04/08/time-lord.html) - Become a Time Lord and control time in your tests
* [Humble Objects - Designing Code You Don’t Hate Testing](https://jhumelsine.github.io/2025/04/14/humble-object.html) - A pattern to help test code that's difficult to test
* [Test Layers: From Unit to System - Building Confidence with the Right Tests at the Right Level](https://jhumelsine.github.io/2025/06/23/test-layers.html) - There's more to testing than Unit Tests
* [Consumer-Driven Contract Testing - Giving the consumer exactly what they asked for](https://jhumelsine.github.io/2025/07/14/cdc-testing.html) - When the Consumer supplies the Test Specifications to its Provider

See: [Automated Testing Interactive AI Notebook](https://notebooklm.google.com/notebook/cdead562-a40d-4f5c-84cb-4368812f4347?_gl=1*uicl85*_ga*NjM2MjkwMzI5LjE3NDg1MzE4MjM.*_ga_W0LDH41ZCB*czE3NDg2Mjk1NzckbzMkZzAkdDE3NDg2Mjk1NzckajYwJGwwJGgw)

# AI and Emerging Topics
## Large Language Models and Generative AI
AI has become a major topic since late 2022 with the introduction of ChatGPT among others. I learn a bit more about how to use them almost daily.

See: [Large Language Models and Generative Interactive AI Notebook](https://notebooklm.google.com/notebook/36b181b7-07b1-443e-86d3-038adc3400ed?_gl=1*1dhb7x1*_ga*NjM2MjkwMzI5LjE3NDg1MzE4MjM.*_ga_W0LDH41ZCB*czE3NDk1NjA5MjQkbzUkZzEkdDE3NDk1NjEzMjQkajYwJGwwJGgw)

### LLM/GenAI Introduction
[LLM/GenAI Introduction](https://jhumelsine.github.io/2024/09/18/llm-genai.html) - Like it or not, the AI Genie is out of the  bottle

### Prompt Engineering Patterns
Prompt Engineering Patterns are the key to getting the best results from Generative AI. These blogs present a few patterns I learned via online courses.

* [Prompt Engineering Patterns 1](https://jhumelsine.github.io/2024/09/25/prompt-engineering-patterns1.html)
* [Prompt Engineering Patterns 2](https://jhumelsine.github.io/2024/10/18/prompt-engineering-patterns2.html)

### AI and Coding
* [The End of Coding as Toil](https://jhumelsine.github.io/2026/05/29/code-and-toil.html)
* [Agentic Coding - I Surrender](https://jhumelsine.github.io/2026/10/15/agentic-ai-surrender.html)

## Interactive AI Notebooks (Google NotebookLM)
I have created interactive AI notebooks for several of my blog series. Each provides an AI interactive experience with some of my central themes. There are several artifacts including an AI generated two-host podcast formatted summary. You can also interact with the generated AI hosts to some degree.

__NOTE:__ A Google account may be required to access Google NotebookLM.

Interactive AI Notebooks:
* [Abstraction](https://notebooklm.google.com/notebook/94884f00-c719-471f-87f6-9225b67922be?_gl=1*1dhb7x1*_ga*NjM2MjkwMzI5LjE3NDg1MzE4MjM.*_ga_W0LDH41ZCB*czE3NDk1NjA5MjQkbzUkZzEkdDE3NDk1NjEzMjQkajYwJGwwJGgw)
* [Design Pattern Foundations](https://notebooklm.google.com/notebook/ec8ed593-cd93-4a65-8615-2233bef3d910?_gl=1*u5eebw*_ga*NjM2MjkwMzI5LjE3NDg1MzE4MjM.*_ga_W0LDH41ZCB*czE3NDk1NjA5MjQkbzUkZzAkdDE3NDk1NjA5MjQkajYwJGwwJGgw)
* [Creational Design Patterns](https://notebooklm.google.com/notebook/8453e55f-55b0-4995-9ca2-5eaca6eef48c)
* [Essential Design Patterns](https://notebooklm.google.com/notebook/a4db6342-c117-4664-b0ed-1aa79d720db7?_gl=1*1dhb7x1*_ga*NjM2MjkwMzI5LjE3NDg1MzE4MjM.*_ga_W0LDH41ZCB*czE3NDk1NjA5MjQkbzUkZzEkdDE3NDk1NjEzMjQkajYwJGwwJGgw)
* [Composable Design Patterns](https://notebooklm.google.com/notebook/bc19b872-144e-4218-8622-023e963becdf?_gl=1*1dhb7x1*_ga*NjM2MjkwMzI5LjE3NDg1MzE4MjM.*_ga_W0LDH41ZCB*czE3NDk1NjA5MjQkbzUkZzEkdDE3NDk1NjEzMjQkajYwJGwwJGgw)
* [Interpreter Design Pattern](https://notebooklm.google.com/notebook/452441d7-f9d9-4a31-9084-a02621271099?_gl=1*1dhb7x1*_ga*NjM2MjkwMzI5LjE3NDg1MzE4MjM.*_ga_W0LDH41ZCB*czE3NDk1NjA5MjQkbzUkZzEkdDE3NDk1NjEzMjQkajYwJGwwJGgw)
* [Hexagonal Architecture](https://notebooklm.google.com/notebook/224c31b5-fac9-441a-9886-8ed071bf1d52?_gl=1*1dhb7x1*_ga*NjM2MjkwMzI5LjE3NDg1MzE4MjM.*_ga_W0LDH41ZCB*czE3NDk1NjA5MjQkbzUkZzEkdDE3NDk1NjEzMjQkajYwJGwwJGgw)
* [Automated Testing](https://notebooklm.google.com/notebook/cdead562-a40d-4f5c-84cb-4368812f4347?_gl=1*uicl85*_ga*NjM2MjkwMzI5LjE3NDg1MzE4MjM.*_ga_W0LDH41ZCB*czE3NDg2Mjk1NzckbzMkZzAkdDE3NDg2Mjk1NzckajYwJGwwJGgw)
* [Large Language Models and Generative AI](https://notebooklm.google.com/notebook/36b181b7-07b1-443e-86d3-038adc3400ed?_gl=1*1dhb7x1*_ga*NjM2MjkwMzI5LjE3NDg1MzE4MjM.*_ga_W0LDH41ZCB*czE3NDk1NjA5MjQkbzUkZzEkdDE3NDk1NjEzMjQkajYwJGwwJGgw)
* [Career Path](https://notebook.google.com/notebook/471bfc93-9727-40c3-8ab1-0c9741cb1c9d)

# Experience and Reflection
## True Stories
The following blog entries feature a few __True Stories__, or maybe they should be called: __True Confessions__. I try to include personal experiences where I can in my blog entries. Sometimes story is the entire blog entry. Sometimes it's just a part of the blog entry.

I keep my previous employers and others anonymous. If I do mention someone by name, I only use their first name, and I get their permission, or I use a pseudonym.

* [What is UML and why you may want to care](https://jhumelsine.github.io/2021/06/22/uml.html) - When [I realized, in an ___Aha!___ moment](https://jhumelsine.github.io/2021/06/22/uml.html#when-i-realized-how-to-use-them), that OMT, the predecessor of UML, is more than just a design tool. It's a way to model the problem that based upon the domain elements and their relationships
* [It's Your Move](https://jhumelsine.github.io/2023/08/24/its-your-move.html) - When I realized that software engineering was more than just knowing the rules of a programming language
* [Getting the Right Abstraction is Hard](https://jhumelsine.github.io/2023/09/22/right-abstraction-is-hard.html) - Where I had one of my [first experiences](https://jhumelsine.github.io/2023/09/22/right-abstraction-is-hard.html#fiber-optic-switch) of working with someone else's code and realizing that it could be designed better
* [Façade Design Pattern](https://jhumelsine.github.io/2023/10/03/facade-design-pattern.html) - Where I encapsulated a really [nasty API](https://jhumelsine.github.io/2023/10/03/facade-design-pattern.html#i-have-to-implement-how-many-classes) away from the rest of my codebase
* [Dependency Injection](https://jhumelsine.github.io/2023/10/09/dependency-injection-design-pattern.html) - Where tightly coupled code limited my team's testing abilities
* [Hexagonal Architecture – Adapter Flexibility](https://jhumelsine.github.io/2023/11/30/hexagonal-architecture-adapter-flexibility.html) - Where adopting [Hexagonal Architecture and an Adapter Dispatcher](https://jhumelsine.github.io/2023/11/30/hexagonal-architecture-adapter-flexibility.html#inspired-by-true-events) provided the flexibility we needed to solve a rather challenging design problem
* [Chain of Responsibility Design Pattern](https://jhumelsine.github.io/2024/02/20/chain-of-responsibility-design-pattern.html) - Where a Chain of Responsibility design solved a problem of different configurations of [Address Books](https://jhumelsine.github.io/2024/02/20/chain-of-responsibility-design-pattern.html#use-case--address-book).
* [Interpreter Design Pattern - Domain-Specific Languages (DSLs)](https://jhumelsine.github.io/2024/03/18/interpreter-design-pattern-dsls.html#my-domain-specific-language-experiences) - Where I briefly summarize a few DSL experiences in my career.
* [Interpreter Design Pattern - Parser and Scanner Theory and Practice](https://jhumelsine.github.io/2024/04/25/interpreter-design-pattern-parser.html#parser-and-scanner-theory-and-practice) - Where I describe my experience of taking Automata Theory and Compiler Design and Implementation in the same semester at college. I was exposed to the same problem, first as theory and then as practice in two separate courses, literally on the same day.
* [Interpreter Design Pattern – Production Example](https://jhumelsine.github.io/2024/05/14/interpreter-design-pattern-production.html) - Where I created a Domain-Specific Language, even when that was not my original intent
* [My Design Process](https://jhumelsine.github.io/2024/05/28/design-process.html) - How I evolve my designs
* [The Conversion of a Unit Test Denier](https://jhumelsine.github.io/2024/06/07/unit-test-convert.html) ... or How I Learned to Stop Worrying and Love Unit Testing
* [Suril, the Semaphore and Me](https://jhumelsine.github.io/2024/07/08/suril-semaphore.html) - How I learned the true meaning of Software Under Test
* [Yuri, the Programming Assignment and Me](https://jhumelsine.github.io/2024/07/22/yuri-evaluator.html) - When I indoctrinated a young mind with TDD
* [Losing Your Job Stinks](https://jhumelsine.github.io/2024/08/11/jobsearch.html) - Where I describe my unemployment experience during a down market after the dot-com bubble burst in the early 2000s
* [Testing Concerns](https://jhumelsine.github.io/2024/09/08/test-concerns.html) - Where I list the lessons I learned when I was on the [QA team](https://jhumelsine.github.io/2024/09/08/test-concerns.html#manual-test-code)
* [Abstraction](https://jhumelsine.github.io/2024/10/30/abstraction.html) - Where I describe the conversation, I had with a mentee at my college alma mater, which inspired this blog
* [What Is Cohesive Abstraction?](https://jhumelsine.github.io/2024/11/27/abstraction-cohesion.html) - Where I describe my experience with [Safety Critial Code](https://jhumelsine.github.io/2024/11/27/abstraction-cohesion.html#safety-critical)
* [A House Divided Against Itself Will Not Stand](https://jhumelsine.github.io/2025/03/07/house-divided.html) - Where I resolve the conflict between [My Design Process](https://jhumelsine.github.io/2024/05/28/design-process.html) and [Test-Driven Development](https://jhumelsine.github.io/2024/07/15/tdd.html#test-driven-development) blog entries
* [Prepping for a demo](https://jhumelsine.github.io/2025/03/28/mutation-testing.html#prepping-for-a-demo) - Where I describe how I stumbled onto [Mutation Testing](https://jhumelsine.github.io/2025/03/28/mutation-testing.html) by accident.
* [Heartbeat or Heart Attack?](https://jhumelsine.github.io/2025/04/08/time-lord.html#heartbeat-or-heart-attack) - Where I describe a bug that took 42 days of continuous execution before it manifested itself in [Mastering Time in Software Testing - Strategies for Temporal Behavior Verification](https://jhumelsine.github.io/2025/04/08/time-lord.html).
* [Deciding upon an Internship](https://jhumelsine.github.io/2026/03/03/internship.html#decision) - Where Tommy, one of my undergraduate Computer Science mentees, described how even internships that weren't a perfect match were still valuable opportunities.
* [Debugging](https://jhumelsine.github.io/2026/04/23/career.html#debugging) - One of my favorite debugging discoveries, where the symptoms were based upon what kind of terminal you were using.

## Cautionary Tales and Principle of Least Astonishment
Cautionary Tales may help others avoid some poor choices I encountered, some of my own making. This section will also contain a few examples of violations of the [Principle of Least Astonishment](https://en.wikipedia.org/wiki/Principle_of_least_astonishment) (POLA):

* [What Is Cohesive Abstraction?](https://jhumelsine.github.io/2024/11/27/abstraction-cohesion.html) - Where I describe a [A Cautionary Tale](https://jhumelsine.github.io/2024/11/27/abstraction-cohesion.html#a-cautionary-tale), which darn near cost me my job
* [Working Effectively with Legacy Code](https://jhumelsine.github.io/2025/03/24/legacy-code.html) - Where an _obvious_ error lurked in the code for months due to the lack of testing in [Hey. This doesn't look right.](https://jhumelsine.github.io/2025/03/24/legacy-code.html#hey-this-doesnt-look-right)
* [Consumer-Driven Contract Testing](https://jhumelsine.github.io/2025/07/14/cdc-testing.html) - Where I describe in [Why Bother?](https://jhumelsine.github.io/2025/07/14/cdc-testing.html#why-bother) that an external provider changed their [contract](https://jhumelsine.github.io/2025/06/10/contracts.html), and we didn't realize it until our customers started to complain.
* [Singleton Design Pattern](https://jhumelsine.github.io/2025/10/31/singleton.html) - Where I describe a Singleton in [You Did What? Why?](https://jhumelsine.github.io/2025/10/31/singleton.html#you-did-what-why-a-real-world-cautionary-tale) that allowed anyone with a reference to it to change its intrinsic state.

# Career Path
Academia doesn't prepare software engineers for their careers.
Here are some suggestions toward thinking about your career:
* [Computer Science vs Software Engineering](https://jhumelsine.github.io/2026/02/11/computer-science-software-engineering.html) - Computer Science and Software Engineering are related, but they are different disciplines. Most developers get a Computer Science degree, but their jobs will be in Software Engineering.
* [Landing a Softare Engineering Intership](https://jhumelsine.github.io/2026/03/03/internship.html) - Preparation for obtaining an intership.
* [Acquiring and Onboarding Your First Job](https://jhumelsine.github.io/2026/03/10/first-job.html) - Getting that first job out of college and transitioning into it.
* [Beyond Onboarding](https://jhumelsine.github.io/2026/04/23/career.html) - Figuring out your first year and launching your career
* [Software Engineering Education Resources](https://jhumelsine.github.io/2026/05/22/continued-learning.html) - Your education continues beyond your degree
    * [The End of Coding as Toil](https://jhumelsine.github.io/2026/05/29/code-and-toil.html) - AI will do most of the coding, but you will do most of the software engineering
    * [Agentic Coding - I Surrender](https://jhumelsine.github.io/2026/10/15/agentic-ai-surrender.html) - I had originally wanted more useful content in this blog entry, but I realized I don't know enough about the rapidly changing Agentic Coding experience to blog about it confidently.
* [Job Loss](https://jhumelsine.github.io/2024/08/11/jobsearch.html) - Software Engineering has been a great career for me, but it wasn't without a few bumps in the road. I wrote this blog when others I knew in the industry were running into the same bumpy road in their careers.
## Retirement
I was planning to wrap up the Career Path series with a single blog entry about retirement. It evolved into its own series:
* [Retirement Introduction](https://jhumelsine.github.io/2026/11/06/retirement-introduction.html) - Introducing retirement and the importance of preparing for it.
* [Financial Literacy](https://jhumelsine.github.io/2026/11/13/financial-literacy.html) - Defining the personal and household financial concepts that form the foundation for retirement planning
* [Retirement Financial Planning](https://jhumelsine.github.io/2026/12/11/retirement-planning.html) - Planning for retirement alongside personal and household financial goals
* [Financial Philosophy](https://jhumelsine.github.io/2026/12/26/financial-philosophy.html) - A grab bag of financial topics, from protecting your income and possessions to finding money you didn't know you had.
* [Retirement Mindset](https://jhumelsine.github.io/2027/01/01/retirement-mindset.html) - Retirement offers an opportunity to rethink how you spend your time, find new sources of fulfillment, and enjoy the freedom to live life on your own terms.
* More to come ...

# Reference
## Complete Code Demos
Many blogs have complete code examples to demo the principles. They are in Java and collected into one file, even if the file contains many interfaces and classes. All examples are self contained within Java. There are not external dependencies to import.

Copy the demo into a Java environment and run it. If you don’t have Java, try this [Online Java Environment](https://www.programiz.com/java-programming/online-compiler/).

Play with the implementation. Add tests. Refactor the demo. Copy the demo into Generative AI platform for analysis and comments.

**NOTE:** While developing this section, it became obvious to me that I had not provided as many complete code demos as I should have. I will slowly add them retroactively and provide references here when provided. I may also reorganize the list once it gets more content.

* [Command Design Pattern](https://jhumelsine.github.io/2023/09/18/command-design-pattern.html#complete-demo-code), which includes an example using [Runnable](https://docs.oracle.com/javase/8/docs/api/java/lang/Runnable.html) and [ExecutorService](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/ExecutorService.html).
* [Strategy Design Pattern](https://jhumelsine.github.io/2023/09/21/strategy-design-pattern.html#complete-demo-code), even if ChatGPT thinks it's a better example for Command.
* [Template Method Design Pattern](https://jhumelsine.github.io/2023/09/26/template-method-design-pattern.html#complete-demo-code), which includes the Hot Drink Template Method to create Coffee, Tea and Hot Cocoa.
* [Adapter Design Pattern](https://jhumelsine.github.io/2023/09/29/adapter-design-pattern.html#complete-demo-code), which includes code examples for both Object Adapter and Class Adapter variants.
* [Factory Design Pattern](https://jhumelsine.github.io/2023/10/07/factory-design-patterns.html#complete-demo-code), which includes a simple static class Factory.
* [Dependency Injection Design Pattern](https://jhumelsine.github.io/2023/10/09/dependency-injection-design-pattern.html#complete-demo-code), which expands upon the Factory example by injecting the Factory acquired interface reference into the application, which allows us to easily test the application.
* [My Design Process](https://jhumelsine.github.io/2024/05/28/design-process.html#references), which includes a Circuit Design implementation for the design featured in the blog.
* [Test Doubles](https://jhumelsine.github.io/2024/07/02/test-doubles.html#complete-demo-code), which includes several hand-crafted Test Doubles.
* I featured a **Rational Expression Evaluator** as a use case example in the [Interpreter Design Pattern](https://jhumelsine.github.io/2024/03/12/interpreter-design-pattern-introduction.html) series. I developed the evaluator across several Interpreter blogs:
    * [Rational Expression Evaluator Grammar Rules](https://jhumelsine.github.io/2024/04/02/interpreter-design-pattern-grammars.html#rational-number-evaluator-grammar-use-case), which define the grammar for my rational expression evaluator example.
    * [Rational Expression Evaluator Grammar to Design](https://jhumelsine.github.io/2024/04/07/interpreter-design-pattern-design.html#grammar-to-design-via-use-case), which defines an OO design that emerges directly from the grammar.
    * [Rational Expression Evaluator](https://jhumelsine.github.io/2024/04/17/interpreter-design-pattern-implementation.html#the-complete-implementation), which is a complete Rational Expression Evaluator implementation, but it does not have a reasonable interface with the user.
    * [Interactive Rational Expression Evaluator](https://jhumelsine.github.io/2024/04/30/interpreter-design-pattern-parser-implementation.html#the-complete-implementation), which defines a Scanner and Parser that evaluates the Rational Expression DSL and executes it via a Read-Eval-Print Loop.
* [Yuri, the Programming Assignment and Me](https://jhumelsine.github.io/2024/07/22/yuri-evaluator.html#the-complete-implementation), which features a recursive implementation for an arithmetic expression evaluator.
* [Working Effectively with Legacy Code](https://jhumelsine.github.io/2025/03/24/legacy-code.html#complete-code-example), which features a small example of iterating through all possible arguments for a legacy method so it can be refactored safely.
* [Mastering Time in Software Testing - Strategies for Temporal Behavior Verification](https://jhumelsine.github.io/2025/04/08/time-lord.html#complete-demo-code), which features an injected `Clock` to take control of time.
* [Abstract Factory Design Pattern](https://jhumelsine.github.io/2025/07/30/abstract-factory.html#complete-demo-code), which features a weapon system consistent with launcher/project pairs, such as rifle/bullet, bow/arrow, etc.
* The [Build Design Pattern](https://jhumelsine.github.io/2025/08/08/builder-introduction.html) required several blogs with several complete phases showing its evolution:
    * [Builder Design Pattern - Basic Implementation](https://jhumelsine.github.io/2025/08/13/builder-basic-impl.html#complete-demo-code), which features building a Pizza using several techniques.
    * [Builder Design Pattern - Complete Implementation](https://jhumelsine.github.io/2025/08/20/builder-complete-impl.html#complete-demo-code), which completes the Pizza Builder example.
    * [Director](https://jhumelsine.github.io/2025/08/27/builders-director.html#complete-demo-code), which champions the Director component of the Builder Pattern as its own pattern featuring a Coffee Shop Drink example.
* [Singleton Design Pattern](https://jhumelsine.github.io/2025/10/31/singleton.html#complete-demo-code), which features several versions of Singleton demonstrating incorrect use, correct use, state injection, etc.
* [Flyweight Design Pattern](https://jhumelsine.github.io/2025/11/14/flyweight.html#complete-demo-code), which features a cloud DVR example.
* [Object Pool Design Pattern](https://jhumelsine.github.io/2025/11/28/object-pool.html#complete-demo-code), which features several versions of an Object Pool.
* [Prototype Design Pattern](https://jhumelsine.github.io/2025/12/23/prototype.html) required a couple blogs, each with its own code example:
    * [Prototype Basics](https://jhumelsine.github.io/2025/12/23/prototype.html#complete-demo-code), which featured a Prototype implementation.
    * [Prototype Shape Rendering Use Case](https://jhumelsine.github.io/2025/12/30/prototype-use-case.html#complete-demo-code), which featured a Shape Rendering example demonstrating how Prototype and Composite can work together.

## Statistics
This started as a retirement project. It quietly became something else.

<table border="1">
  <thead>
    <tr>
      <th>Year</th>
      <th>Blogs</th>
      <th>Words</th>
      <th>Countries Reached</th>
      <th>Most Views</th>
      <th>Comments</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>2021</strong></td>
      <td style="text-align: right;">1</td>
      <td style="text-align: right;">1,278</td>
      <td>N/A</td>
      <td><a href="https://jhumelsine.github.io/2021/06/22/uml.html">What is UML</a></td>
      <td>First prototype blog about UML to set up the environment on GitHub.</td>
    </tr>
     
    <tr>
      <td><strong>2022</strong></td>
      <td style="text-align: right;">0</td>
      <td style="text-align: right;">0</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Still employed; did not start blogging yet.</td>
    </tr>
    
    <tr>
      <td><strong>2023</strong></td>
      <td style="text-align: right;">21</td>
      <td style="text-align: right;">38,229</td>
      <td style="text-align: right;">46</td>
      <td><a href="https://jhumelsine.github.io/2023/10/24/hexagonal-architecture-introduction.html">Hexagonal Architecture Introduction</a>
         <br><br>
         <a href="https://jhumelsine.github.io/2023/09/22/right-abstraction-is-hard.html">Getting the Right Abstraction is Hard</a>
         <br><br>
         <a href="https://jhumelsine.github.io/2023/12/15/bumper-sticker-computer-science-software-engineering.html">Bumper Sticker Computer Science and Software Engineering</a>
      </td>
      <td>Topics covered were Design Pattern Introduction, Essential Design Patterns and Hexagonal Architecture.</td>
    </tr>
    
    <tr>
      <td><strong>2024</strong></td>
      <td style="text-align: right;">35</td>
      <td style="text-align: right;">109,944</td>
      <td style="text-align: right;">73</td>
      <td><a href="https://jhumelsine.github.io/2024/03/18/interpreter-design-pattern-dsls.html">Domain Specific Languages</a>
         <br><br>
         <a href="https://jhumelsine.github.io/2024/07/15/tdd.html">Test-Driven Development</a>
         <br><br>
         <a href="https://jhumelsine.github.io/2024/06/07/unit-test-convert.html">The Conversion of a Unit Test Denier</a>
      </td>
      <td>Topics covered were Composable Design Patterns, Interpreter Design Pattern, Automated Testing, LLMs/GenAIs and Abstraction.</td>
    </tr>
     
    <tr>
      <td><strong>2025</strong></td>
      <td style="text-align: right;">21</td>
      <td style="text-align: right;">71,033</td>
      <td style="text-align: right;">98</td>
      <td><a href="https://jhumelsine.github.io/2024/03/06/specification-design-pattern.html">Specification Design Pattern</a>
         <br><br>
         <a href="https://jhumelsine.github.io/2024/06/07/unit-test-convert.html">The Conversion of a Unit Test Denier</a>
         <br><br>
         <a href="https://jhumelsine.github.io/2025/03/24/legacy-code.html">Working Effectively with Legacy Code</a>
      </td>
      <td>Specification is from early 2024, but it was by far the most viewed page. It's in first page results of a few search engines.
         <br><br>
         2025 completed Automated Testing and covered Creational Design Patterns
      </td>
    </tr>

      <td><strong>2026</strong></td>
      <td style="text-align: right;">11</td>
      <td style="text-align: right;">36,810</td>
      <td style="text-align: right;">123</td>
      <td><a href="https://jhumelsine.github.io/2024/03/06/specification-design-pattern.html">Specification Design Pattern</a>
         <br><br>
         <a href="https://jhumelsine.github.io/2024/07/15/tdd.html">Writing Tests Before Implementation</a>
         <br><br>
         <a href="https://jhumelsine.github.io/2025/11/28/object-pool.html">Object Pool Design Pattern</a>
      </td>
      <td>Specification is still the most viewed page by a mile.
         <br><br>
         2026 diverged a bit into my Career Path series.
      </td>
    </tr>

    
    <tr>
      <td><strong>Cumulative</strong></td>
      <td style="text-align: right;"><strong>99</strong></td>
      <td style="text-align: right;"><strong>257,794</strong></td>
      <td style="text-align: right;"><strong>131</strong></td>
      <td>
         <a href="https://jhumelsine.github.io/2024/03/06/specification-design-pattern.html">Specification Design Pattern</a>
         <br><br>
         <a href="https://jhumelsine.github.io/2024/07/15/tdd.html">Writing Tests Before Implementation</a>
         <br><br>
         <a href="https://jhumelsine.github.io/2023/10/24/hexagonal-architecture-introduction.html">Hexagonal Architecture Introduction</a>
      </td>
      <td></td>
    </tr>
  </tbody>
</table>
