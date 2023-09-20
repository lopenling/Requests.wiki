## Background

A simple way to understand what we have done so far, and what we want to do, is through three points; the objective, the current status, and immediate challenges. 

### The Objective

First, the objective is to have an end-to-end translation ecosystem that is specifically made for the translation of Tibetan texts. Among all Tibetan texts, most are various Buddhist texts. Here, our interest is specifically in Tibetan texts focusing on Buddhist topics. 

The meaning of an end-to-end translation ecosystem can be understood through the contrast where everything having to do with the translation project can be managed from a single place vs. having to go to multiple places. Once everything having to do with the translation project can be managed from a single place, the objective has been achieved.

The specific requirements for such an end-to-end translation ecosystem fall under three phases of work and in total nine sub-phases. These can be witnessed in the below graphic.

<img width="800" alt="Screenshot 2023-02-14 at 13 12 43" src="https://user-images.githubusercontent.com/7943188/218720654-06347a0a-b225-49c9-9fe6-4e50f6083b15.png">

### The Current Status

At the moment, the required capabilities for managing a project are spread across several different systems:

- [Transifex](https://transifex.com)
- [Github](https://github.com)
- [Botok](https://github.com/OpenPecha/Botok)
- [Pecha.Jobs](https://pecha.jobs)
- [Padma.io](https://padma.io)
- [BuddhistCAT](https://buddhistcat.github.io/Docs/)

**Transifex** is used for most things falling under the `Translation` phase. The interaction between translators, editors, and scholars takes mostly place on Transifex.

**Github** is used for managing various backend processes that are not possible to handle in Transifex. For example, the `Publish` sub-phase is entirely handled on Github.

**Botok** is used for the `Segment` sub-phase.

**Pecha.Jobs** is used for the `Preparation` phase.

**Padma.io** is used for glossary lookups.

**BuddhistCAT** is the way in which the things are tied together somewhat, including a browser extension that improves the experience in Transifex.

Everything else is done in an ad-hoc manner as per dictated by the needs of the project and the resourcefulness of the project participants.

### The Immediate Challenges

In addition to having the workflow far from being in a single place, there are some very important limitations in Transifex, which should be addressed in the initial build of our own system.

