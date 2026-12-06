# FreeCAD Developer Meeting

**Sunday, 6 December 2026 15:30h UTC**

Meeting link: https://meet.jit.si/FreeCAD-devs-meeting

1. **Meeting Repo Moved** (chennes)

If you're reading this agenda, you figured that out.

2. **26.3.0 Released** (chennes)

Yes, I'm writing this agenda item before @maxwxyz actually pushed the button. But I bet he did it.

3. **New Website is Live** (chennes)

Awesome work by @marcuspollio and company

4. **Infrastructure (mostly) migrated to Infomaniak** (chennes)

* Digital Ocean discontinued their Open Source Credits program, and were way more expensive without it.
* Forums and Wiki not moved yet.
* Forums will migrate from phpbb to Discourse
* Devtalk served its purpose and will go away

5. **Sketcher Needs Help** (chennes)

* SketchObject is a mess
* Tests are horribly inadequate
* Changing anything breaks something
* If fixing that sounds like your idea of a good time, let's meet!


6. **Developer documentation** (Flaviu)

* [Website](https://www.freecad.org/dev/setup/build/) points to the [Wiki](https://wiki.freecad.org/Compile_on_Linux) points to the [developer handbook](https://freecad.github.io/DevelopersHandbook/gettingstarted/#pixi) points back to the website
* In my opinion, developer docs should be self-contained in the main repo
  * will make it easy to keep them up-to-date with releases
  * including build environments, conventions, procedures
* Redirect existing pages or include a HUGE un-ignorable banner pointing people to CONTRIBUTING.md
* Move the policy doc at CONTRIBUTING.md somewhere else and make CONTRIBUTING.md targeted towards contributors


7. **27.1 planning** (Louis)

* What would you like to see for the next release?
* What do you expect from a  *quality-focused* release?
* What do you plan to work on?

8. **Making testing better** (Louis)

* Testing is not great
* Making it better, one step at a time
    * [Rendering tests with baselines](https://github.com/FreeCAD/FreeCAD/pull/33646)
    * [Automatic test discovery](https://github.com/FreeCAD/FreeCAD/issues/34848)
    * [Using ctest as a unified runner](https://github.com/FreeCAD/FreeCAD/issues/34849)
    * [Coverage metrics](https://github.com/FreeCAD/FreeCAD/pull/31094)
    * [XML-based interaction tests](https://github.com/FreeCAD/FreeCAD/pull/32535)
    * (per-workbench?) Testing framework
