---
title: "Client File Naming and Folder Structure: A Simple System for Small Teams"
seoTitle: "Client File Naming Convention & Folder Structure Guide | IntakeKit"
description: "A practical client record system for small businesses: a six-token file naming convention, client-first folder hierarchy, version and status rules and an archive that stays findable."
keyword: "client file naming convention"
targetKeyword: "client file naming convention"
publishDate: 2026-12-25
updatedDate: 2026-12-25
draft: false
category: "File Organization"
readingTime: "9 min read"
readMinutes: 9
featuredToolPath: "/tools/file-naming-generator/"
featuredTool: "/tools/file-naming-generator/"
faqs:
  - q: "What is the best file naming convention for client records?"
    a: "A practical pattern is date, client code, project code, document type, version and status, joined with one separator. For example: 2026-05-12_C1042_P17_Brief_v02_Approved.pdf. Keep the order and meaning consistent."
  - q: "Should the date be at the start or the end of the file name?"
    a: "Put the date at the start when you want files to sort chronologically in a folder or file list. Put it at the end only if the document type is the main way people search. Most client record systems work better with the date first."
  - q: "How should versions be named?"
    a: "Use a two-digit version such as v01, v02 and v03. Avoid final, final2 and latest, which are impossible to sort and easy to misread. Add a status token so a draft is never mistaken for an approved file."
  - q: "How deep should a client folder hierarchy be?"
    a: "Three or four levels is a practical maximum: root, client, project and document type. Deeper paths are harder to browse, break in shared links and take longer to click through."
---

A client file name is a small interface. Before anyone opens the document, they read the name and decide whether it is the right file. If the name is final_v2.pdf, they open it and hope. If the name is 2026-05-12_C1042_P17_Brief_v02_Approved.pdf, they know the date, the client, the project, the document type, the version and the status without opening anything.

That is the whole idea behind a naming convention: one order, one separator and one meaning per token, used on every file. This guide walks through the naming pattern, the folder hierarchy and the rules that keep both from drifting. The arithmetic matches the free [file naming generator](/intakekit/tools/file-naming-generator/) and the [client folder hierarchy builder](/intakekit/tools/folder-structure-builder/).

## Why file names fail

File names fail when they depend on memory. The person who saved final_final_v2.pdf knows it is the approved homepage banner. Two weeks later, a colleague sees three files with similar names and has to open each one. A client receives a download called document.pdf and forwards the wrong version.

A consistent name answers four questions at once: when was this created or issued, whose record is it, what document is it and is this the version that should be used. That is enough to stop most of the searching, forwarding and version confusion.

## A six-token naming convention

The IntakeKit generator uses six tokens: date, client code, project code, document type, version and status. For a brief approved on May 12, 2026 for client C1042 on project P17, the file name is:

`2026-05-12_C1042_P17_Brief_v02_Approved.pdf`

The date comes first so files sort chronologically. The client code and project code are short and match the folder tree. The document type is a controlled word such as Brief, Contract, Invoice, Feedback, Handoff or Approval. Version is a two-digit number. Status is Draft, Review, Approved or Final.

| File name | What is wrong | What the convention fixes |
| --- | --- | --- |
| final_final_v2.pdf | No date, client, project or document type | Every token is explicit and searchable |
| client-doc-new.docx | No date, no project code, vague document type | Date and project code sort the record |
| scan_0043.pdf | No client, no type, no status | Document type and client code identify the file |
| 2026-05-12_C1042_P17_Brief_v02_Approved.pdf | Long, but complete | Date, client, project, type, version and status |

One separator is enough. Underscores read well in links; dashes are easier to click in some chat tools. Pick one and use it everywhere. If the name gets too long, shorten the project code rather than dropping the date or the client.

## Client-first folder structure

Most small service businesses work best with a client-first hierarchy. The top folder is the client, the next level is the project, and the next level is the document type. A typical path is `Clients/C1042_SpringLaunch/02_Contracts/`.

| Structure | Example path | Strength | Watch-out |
| --- | --- | --- | --- |
| Client-first | Clients/C1042_SpringLaunch/02_Contracts/ | Familiar per client, easy handoff | Project names can repeat across clients |
| Project-first | Projects/P17_SpringLaunch/C1042/02_Contracts/ | Good for a studio thinking in projects | Client-wide search is harder |
| Date-first | 2026/05/C1042_SpringLaunch/ | Good for high-volume, short-cycle work | Client name sits lower in the path |

Client-first is easier to hand off because anyone who needs a document starts with the client name. Project-first works for a studio with many one-off projects per client. Date-first suits high-volume work where chronology matters more than client browsing. The important rule is to pick one and not mix the structures.

## How many folders and how deep

A folder structure grows faster than expected. Take 22 active clients, 3 projects per client and 4 document folders per project. That is 22 client folders, 66 project folders and 264 document folders. Add 22 archive folders and 3 template folders, and the system has 377 folders. At 9 documents per project, it holds about 594 files.

The average client has 17 folders, and the path depth is four levels: root, client, project and document type. Four levels is a practical maximum. Deeper paths are slow to browse, break in shared links and take longer to click through. If a folder needs another level, consider whether two folders should be merged.

## Version and status rules

Version numbers should be two digits: v01, v02, v03. Avoid final, final2 and latest. A version number sorts correctly and makes it obvious which file came first. Keep the old version in an archive or a `_Old` folder until the new version is approved; after approval, move the old version out of the active folder.

Status tells the reader whether the file is safe to use. Draft is still being written. Review is waiting for comments. Approved has sign-off. Final is the released version. A status token is especially useful when files are shared with clients: a draft and an approved file should never look the same.

## Retention and archive

Closed client folders should be moved to an archive, not deleted. The archive keeps the same naming convention and a retention date. How long to keep records depends on contracts, tax rules and your insurer; some businesses keep client records for five to seven years. Check the requirement for your country and industry rather than guessing.

The archive should sit at the same level as active clients so it is easy to find. Inside, keep the client folder intact. A future repeat job or a question about an old project starts from the same folder, not from a search through old email.

Keep the folder path short enough to survive a shared link, a backup tool and a chat message. A path that runs past the visible width of a file manager is hard to scan and often gets truncated. If a client or project name is long, use the client code and a short project label in the folder, then put the full name in the record index. The file name does not need to repeat every word in the path; it needs enough context to make sense when the file is downloaded, emailed or moved.

## A six-step rollout

1. Choose the top-level order and the document folder list. Four to five folders per project is enough for most small businesses.
2. Set the six tokens and one separator. Write the pattern on one page and share it with everyone who saves files.
3. Create one template folder and copy it for each new client. Do not rebuild the structure by hand.
4. Move active clients into the new structure first, then archive closed clients.
5. Clean the file names in the active folders. Fix the worst offenders first: final_v2, scan numbers and names with no client code.
6. Review after one month. If a folder is never used, remove it; if a name pattern keeps appearing, update the convention.

The [file naming generator](/intakekit/tools/file-naming-generator/) builds examples from the tokens. The [folder hierarchy builder](/intakekit/tools/folder-structure-builder/) estimates the folders, files and path depth before you create them.

## Common mistakes

The first mistake is mixing client-first and project-first on different days. The second is using spaces and underscores in the same folder. The third is putting every document in a single project folder with no document type. The fourth is keeping old versions in the active folder, which makes the approved file harder to spot.

The fifth is choosing a structure that is too deep for the team to maintain. The sixth is treating the archive as a deletion pile. A record system works when a new client, a colleague and a future version of you can all find the right file without asking.

## Frequently Asked Questions

### What is the best file naming convention for client records?

A practical pattern is date, client code, project code, document type, version and status, joined with one separator. For example: 2026-05-12_C1042_P17_Brief_v02_Approved.pdf. Keep the order and meaning consistent.

### Should the date be at the start or the end of the file name?

Put the date at the start when you want files to sort chronologically in a folder or file list. Put it at the end only if the document type is the main way people search. Most client record systems work better with the date first.

### How should versions be named?

Use a two-digit version such as v01, v02 and v03. Avoid final, final2 and latest, which are impossible to sort and easy to misread. Add a status token so a draft is never mistaken for an approved file.

### How deep should a client folder hierarchy be?

Three or four levels is a practical maximum: root, client, project and document type. Deeper paths are harder to browse, break in shared links and take longer to click through.

If you want the intake form, field audit, file naming generator and folder map in one offline workbook, [get the IntakeKit Business Intake & Feedback Forms Pack](/intakekit/pro-kit/). It is $19 once, delivered as an instant download with no monthly fees.
