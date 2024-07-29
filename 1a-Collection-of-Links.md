*Last edited on 21.07.2024*

# Documenting

## Tools

* Generate Call Diagrams from C Code: GNU cflow and graphviz:dot
  * [Notes on 42_shared_notes][42_shared_notes_cflow_and_dots]
  * [Video][video_cflow]

[42_shared_notes_cflow_and_dots]: https://github.com/rciak/42_shared_notes/wiki/Avoid-getting-upset-by-some-Set-Ups#-cflow-and-dot
[video_cflow]: https://www.youtube.com/watch?v=p8sC9k1UhmE

#### Markdown
* [The Ultimate Markdown Cheat Sheet][markdown_ultimate_cheat_sheet]
  * [Tables][markdown_ultimate_cheat_sheet_tables]

[markdown_ultimate_cheat_sheet]: https://github.com/lifeparticle/Markdown-Cheatsheet
[markdown_ultimate_cheat_sheet_tables]: https://github.com/lifeparticle/Markdown-Cheatsheet?tab=readme-ov-file#tables

#### Conventional Commits
* [Free Code Camp][git_log_messages]
  * [conventionalcommits.org]
    
[git_log_messages]: https://www.freecodecamp.org/news/how-to-write-better-git-commit-messages/#:~:text=feat%20%E2%80%93%20a%20new%20feature%20is,bug%20nor%20adds%20a%20feature
[conventionalcommits.org]: https://www.conventionalcommits.org/en/v1.0.0/

# Articles

* [10 Best AI Coding Assistant tools][blog_10_Best_AI_Coding] by the *CodiumAI Team*, (re?)published on 07.05.2024 (13 min read)  
  [[Own Notes]][own_blog_10_Best_AI_Coding] (Condensed)

[blog_10_Best_AI_Coding]: https://www.codium.ai/blog/10-best-ai-coding-assistant-tools-in-2023/
[own_blog_10_Best_AI_Coding]: https://github.com/rciak/42_shared_notes/wiki/10-Best-AI-Coding-Assistant-Tools-in-2024


# Learning Platforms

* [Udemy][udemy]
  * [Git][udemy_git]

   [udemy]: https://www.udemy.com/
   [udemy_git]: https://www.udemy.com/cart/subscribe/course/3889728/


# 42 - Organizing

* [Find peers][find_peers]

[find_peers]: https://find-peers.codam.nl/Vienna

# 42 - Projects

**Preliminary remark:** Whether a link is likely usefull for a project or not is indicated by the ✅ and ❌ 
in the subsequent tables.

## Materials for Lookup and Learning

**Notes**: 
* Probably the [Compact Intro][cmpt_intro] on Greg's Wiki and the [Intro Article][bash_intro] by Jarret B are a good start.
* More Details can be found in the [Annotated Bash (Reference) Manual (Minishell Edition)][ann_ref_man].
  * It has Highlightings for Minishell and partially clickable Annotations, cf. the first blue Annotation.
  * It is based on the slightly older Bash Reference Manual for Bash Version 5.1.
  * It should be **opened with Document Viewer (Evince)**:
    * Some browsers (including Chrome and Brave) fail to display the annotations completely.
    * The annotations were created with the Gnome Document Viewer Evince Version 42.3 .
* A word of warning regarding the *Bash Man Page*: The Definitions section in there seems weird; the one in the Bash (Reference) Manual below
  is longer and likely more correct:  
  The notion of a *token* and a *word* are distinguished, in contrast to the Bash Man Page (GNU bash, version 5.1.16(1)-release (x86_64-pc- 
  linux-gnu), where the definitions section reads like that they are synonyms.)



| Link                                  | Short note                | Minishell  | Pipex |
| ------------------------------------- | :------------------------ | :--------: | :---: |
| [Shell Command Language][sh_com_lang] | The Open Group Base Specs.|     ✅     |   ❌? |
| [Bash Manual][bash_manual]            | GNU Bash Manual           |     ✅     |   ❌? |
| [Annotated Bash Manual][ann_ref_man]  | **Minishell Edition**<br/>Browsers can miss some annotations --><br/>Open with Document Viewer (Evince) instead!|     ✅     |   ❌? |
| [Notes Minishell][my_publ_mish_notes] | My own public notes       |     ✅     |   ❌? |
|                                       |                           |            |       |
| [Compact Intro, Wiki Greg][cmpt_intro]| **Bash Parsing**, cf. next|     ✅     |   ❌? |
| [Intro Article, Jarret B][bash_intro] |**Command-line Processing**|     ✅     |   ❌? |
| [Readme, Lea][Lea_minishell_readme]   | Deep, *CI/CD Framework*   |     ✅     |   ❌? |
| [Readme, twagger][twagger_mish_readme]| Dia's: Lexer & Parser     |     ✅     |   ❌? |
|                                       |                           |            |       |
| [Guide to Pipex][guide_to_pipex]      | Includes common mistakes! |     ✅     |   ✅  |
|                                       |                           |            |       |
| [42 Cheatsheet, Agavrel][agavrel_42cs]| 42 and 50 years C         |     ✅     |   ❌? |
|                                       |                           |            |       |
| [Mastering-42][haglobah_mastering_42] | Tutorial collection¹      |     ✅     |   ✅  |
| [Topics: Minishell][topics_minishell] | Collection                |     ✅     |   ❌? |

¹ by haglobah
  

[sh_com_lang]: https://pubs.opengroup.org/onlinepubs/009695399/utilities/xcu_chap02.html#tag_02
[bash_manual]: https://www.gnu.org/software/bash/manual/
[ann_ref_man]: ./files/manual-reference-for-Bash_5.1_highlighted_v1.0.pdf
[my_publ_mish_notes]: https://github.com/rciak/42_shared_notes/wiki/42-C3-Minishell

[cmpt_intro]: https://mywiki.wooledge.org/BashParser
[bash_intro]: https://www.linux.org/threads/bash-03-%E2%80%93-command-line-processing.38676/
[Lea_minishell_readme]: https://github.com/LeaYeh/minishell
[twagger_mish_readme]: https://github.com/twagger/minishell

[guide_to_pipex]: https://reactive.so/post/42-a-comprehensive-guide-to-pipex

[agavrel_42cs]: https://github.com/agavrel/42_CheatSheet

[haglobah_mastering_42]: https://haglobah.github.io/Mastering-42/
[topics_minishell]: https://github.com/topics/minishell

## Evaluating and Testing

| Link                                  | Short note                | Minishell  |
| ------------------------------------- | :------------------------ | :-------:  |
| [42_tests][tests_benni]               | Ideas and Tests for Evals |     ✅     | 
| [improved-eval-sheets][testcases_arthur] | Some Testcases³        |     ✅     |
|                                       |                           |            |
| [zstenger93][zstenger93_minishell_tester]| Big Minishell Tester   |     ✅     |
| [Minishell Tester][lea_minishell_tester] | Fork by Lea Yeh        |     ✅     |
| [thallard][thallard_minishell_tester] | own tests easy to add?!   |     ✅     |
| [Lukas Kuhn][kuhn_minishell_tester]   | Another Minishell Tester  |     ✅     |

² by Benjamin Pöchlauer  
³ by Arthur Bied-Charreton

[tests_benni]: https://github.com/poechlauerbe/42_tests
[testcases_arthur]: https://github.com/42evaluations/improved-eval-sheets

[zstenger93_minishell_tester]: https://github.com/zstenger93/42_minishell_tester
[lea_minishell_tester]: https://github.com/LeaYeh/42_minishell_tester
[thallard_minishell_tester]: https://github.com/thallard/minishell_tester
[kuhn_minishell_tester]: https://github.com/LucasKuhn/minishell_tester




# Miscellaneous
 
# Buffer: for not yet sorted in links...



