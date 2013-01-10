TODO qiBuild
=============

Here's a list of all the subject that are planned or in progress
in ``qibuild`` development, not in any particular order


Automatic testing on Windows and mac
-------------------------------------

This is not done, and given the highly cross-platform of qibuild, this is just
unacceptable


Cleanup qisys
--------------

`qisys` was a missing abstraction layer that did not exist between
`qisrc`, `qidoc`, and `qibuild`.

Not really done, not really clear what goes where.

Hopefully we should see more abstract classes landing in `qisys`,
with concrete code in the various actions

Anyway, we should at least put `qixml` inside `qisys`

Separate guessing project from cwd and argument parsing
---------------------------------------------------------

Currently the behavior is too different between every tool

Each tool has its one way to guess the project from the working dir,
and solve deps.

Plus the guessing is currently done in the same place as the command line
parsing, which is not good.

Ideally, here's what the code should look like
```
# qidoc.actions.build

def do(args):
    doc_worktree = get_doc_worktree(args) # calls qisys.guess_worktree_path
    projects = qidoc.get_projects(doc_worktree, args)  -> list of DocProjct

    for p in projets:
        p.configure(single=arg.single)
        p.build(single=arg.single)

# qibuild.actions.make

def do(args):
    build_worktree = get_build_worktree(args)
    projects = qibuild.get_projects(doc_worktree, args)  -> list of BuildProject
    for p in projets:
        p.build(num_jobs=args.num_jobs)
```

Change qiproject.xml syntax
---------------------------


Old :

```
<project name="foo" >
  <depends runtime="true" buildtime="true" names="bar"  />
  <sphinxdoc name="foo" src="doc" />
</project>
```

New:

```
<!-- in foo/qiproject.xml -->
<project version="1" />
  <qibuild  name="foo" />
    <depends runtime="true" buildtime="true" names="bar"  />
  </qibuild>
  <project src="doc" />
</project>

<!-- in foo/doc/qiproject.xml -->
<project version="1" />
  <qidoc>
    <sphinx name="foo" />
  </qidoc>
```


Changes:

* Only the `<project>` tags are parsed to find the nested projects, and
  you can do it without having to know about any `qidoc` or `qibuild`
  specificity

* Projects no longer have names, only doc projects, or build projects have one


This causes the following changes in `qisys`

* ``qisys.Project`` now have a path and a parent project, but no ``git_project``

* ``qisys.Worktree`` does not have a concept of build projects (done in
  ``qibuild.BuildWorktree``), or git projects (done in ``qisrc.GitWorktree``)

``qidoc``, ``qibuild`` and ``qisrc`` can now parse the ``qiproject.xml`` for relevant information
in anyway they want


Move build dependency resolution into ``qibuild.Project``
-----------------------------------------------------------


Right now this is done by ``qibuild.cmdparse``, in ``qidoc`` the dependency
resolution is done by ``qidoc.Documentation`` instead:

```

    # in qidoc.Documentation

    class DocProject:

        def configure(self):
            if self._configured:
                pass

            for dep in self.depends:
                dep.configure()

            self._configured = True

```

For the sake of consistency, we should see a similar pattern in ``qibuild.Project`` too

.. note:: It will be harder to get the number of dependencies in advance, but we can
  do it by using a "two pass" algorithm ?


This also means that we get rid the following qibuild feature:

* If you have a toolchain with a package named world, *and* a project named
  *world*, and a project named *hello*, then:

  * if you run ``qibuild configure hello`` only ``hello`` will be configure

  * unless you specify ``world`` on the command line, like this : ``qibuild configure world hello``

This feature was never used, and in practice it does not work because the pre-compiled
``world`` package can easily become out of date ...

It's much safer to always configure ``world``.

Introduce a worktree cache
---------------------------

Right now when the ``.qi/worktree.xml`` and the file system disagree, ``qibuild`` tries
to cope but does not do it very well ...

* qisrc will do nothing unless ``-a`` is used

* qibuild configure will try to do very clever stuff and fail most of the time

* qisrc list can detect some of the problems and fix them, but requires user
  intervention to do so


The idea instead is to have a ``cache`` for every action:

* a worktree cache for every project path *and* their subprojects

* a git cache for every git config (what branch they are supposed to track, whether they are on revi

  their remote url)

* a build cache for every buildable project

And then every action will check the cache before doing anything (check that every subproject
exists, that there is not ``qiproject.xml`` without a ``<project src=".. ">`` in the
parent project (unless there are in different git projects )

The build cache could be useful to avoid calling ``qibuild configure`` again when a dependency
did not change (re-cleaning the CMake cache and re-parsing every target deps takes some time)


Get rid of the Toc object
--------------------------

The Toc class is a classic example of the "glob" anti-design pattern.

It does too much and, worse, does not do it well, for instance
``toc.configure_project()``  does *not* solve dependencies, and you have
to use ``qibuild.cmdparse`` or ``qisys.run_action`` to do it.


Add metadata in the qitoolchain package format
----------------------------------------------

At the very least ``name``, ``version`` and ``arch``.

Tracking dependencies may be a good idea, too.

This will allow to replace ``qitoolchain add-package foo foo.zip`` with
``qitoolchain add-package foo.zip`` with makes much more sense

Also : use XML for persistent storage of toolchain packages and add override
config files to track the packages the user manually adds or removes

This will solve the bug ``qitoolchain remove-package boost; qitoolchain update`` that
makes boost reappear in the toolchain.


Use build dependencies when using qisrc sync
--------------------------------------------

I have no idea on how to do that in a clean way ....

Forbid nested git projects
---------------------------

This is just confusing, and qisrc handles git submodules just fine if you really need this feature.


Cleanup qibuild.ctest
---------------------

Enough said. The code is quite complex, multi-threaded and not tested at all.

We also know it's buggy, for instance it can dead lock when zombies are created (on Windows)

Factorize qi_create_test() and qi_create_perf_test()
-----------------------------------------------------

It maybe a good idea to remove the compatibility with
pure cmake tests.

Instead, only use qi_create_test and generate custom
files instead (thus we no longer have to parse cmake-generated
cmake code)

It became easier to write code like this:

  qi_create_test(... NIGHTLY)
  qi_create_test(.... PERF)

Introduce options like ``WITH_TESTS``, ``WITH_PERF_TESTS``
instead of having to deal with ``BUILD_TESTS`` and ``enable_testing()``

Implement ``qibuild deploy --with-tests`` without
having install rules for the tests

Do not use the --xml-output feature of gtest.
It seems easier to keep the executable name and the full
output of the test rater than to hope that people
will write meaningful assertions and name their tests
properly ...

Optimize qi_use_lib / qi_stage_lib
-----------------------------------

Right now the ``qibuild configure`` can get very long for big projects.

There's several ways to optimize this, notably by:

* avoiding recursion (calling functions is very costly in CMake)

* avoid using the cache for global variables and use global properties instead


Hide the qisrc manifest
-----------------------

qisrc uses a git url with xml files instead to get the list of the git
projects and their paths.

It can also automatically configure the project for gerrit.

But what happens if you want to put the manifest repository itself
under code review ?

Today you have no solution.

Right now the manifest is cloned into the worktree in a hard coded
path ``manifests/default``, which makes it possible to push new
changes to the ``default.xml`` file, but can lead to interesting bugs
if you checkout the wrong branch or have a unresolved conflict in the XML
files ...

So the idea instead is to use a hidden, bar clone of the manifest in ``.qi/manifests/default.git``,
and if you want to put the manifest under code review, just do it explicitly like any
other project in the ``default.xml`` file


Implement qisrc groups
----------------------

Sometimes, for instance when working with a VPN, you don't want to clone everything.

We solved the problem before for the feeds by making it possible for the feed
to include an other feed recursively, like this:

```

   <!-- in feeds/default.xml -->

   <feed>
     <package name="boost"  />

     <feed url="nonfree.xml" />
   </feed>

   <!-- in feeds/nonfree.xml -->

   <feed>
    <package name="..." >
   </feed>

```

This does not scale well and make it hard to get the name of *every* git project.

A better idea would be to have groups instead:

```

   <group name="core" >
      <project name="gtest/gtest.git" />
      <project name="qi/qi.git" />
      <project name="qi/qimessaging.git" />
   <group name="naoqi">
     <project name="naoqi/libnaoqi.git" />
     <project name="naoqi/naoqi.git" />
  </group>

```


And then you can use ``qisrc sync -g core -g naoqi``
Which also means that we have only one place to patch if
``qimessaging`` has a new dependency in a new repository

Of course, you can have dependencies between groups
(for instance to make sure every group has at
least gtest and libqi)

Make it possible to move a project
-----------------------------------

Assuming you go from

```

    <manifest>
      <project name="foo/foo.git" path="foo" />
    </manifest>
```

to

```

    <manifest>
      <project name="foo/foo.git" path="lib/libfoo" />
    </manifest>

```

What is going to happen is:

* foo is going to be clone again in ``lib/libfoo``

* ``qibuild configure`` will complain that there are two projects named ``foo``,
  until the user manually removed the old copy in ``foo``

Do we need to do more ? It seems very hard to do so while making sure
no data loss is possible.  (That being said, ``repo`` does it, so it's possible)


Install dependencies when there are not using qibuild/cmake
------------------------------------------------------------

``qibuild`` does lots of black magic so that you can find dependencies and headers paths
from the sources and build dir of your project, without using the "global cmake registry"
or any other tricks.

However:

* this means you can have problems with your headers install rules and not see them
* this also means you cannot easily depdend of a project not using qibuild (even if it uses CMake),
  or a project using autotools

The solution is simple: After building a dependency, install it to ``QI_WOKTREE/root``  and
just set ``CMAKE_INSTALL_PREFIX`` to ``QI_WOKTREE/root``

This will work with any build system, (provided they have correct install rules), and will
force people to have correct install rules.

Problem:
 * how do you share private libs across different projects ?


Generalize qibuild create
--------------------------

Right now ``qibuild create`` only knows how to create a very basic project.

It should be nice for it to know how to create arbitrary from any skeleton, for instance
by reading a git project from the manifest


```
 <templates>
   <template name="lib" />
   <template name="qimessaging-service" />
   <template name="naoqi-module" />
 </templates>
```

And then you can just use `qibuild create lib --name libfoo`, `qibuild create naoqi-module MyModule`
and so on ...


Proper support for multi conf IDE
----------------------------------

A multi conf IDE is a IDE for which you only call CMake once (and then have only one build dir),
and once the IDE project is generated, the user can switch the build type from the IDE.

Examples are Visual Studio and XCode.
(QtCreator and Eclipse have no problems using several build dirs)

The solution for Visual Studio was to suffix every debug binary and library with a `_d`, but
this does not work on XCode

The solution is to stop having the generated cmake code, the binaries and the libraries in `build-dir/sdk`
instead

* put the cmake code in `build-dir/sdk/cmake`

* for mutliconf ides, put libs in `build-dir/sdk-debug/lib/`, and in `build-dir/sdk-releases/lib/`



Make it possible to use qidoc without a `templates` repo
-----------------------------------------------------------

This is just annoying and it's harder to build the qibuild documentation than it should.

Make it possible to use `qibuild` without a worktree
--------------------------------------------------------

It would be nice to be able to run `qibuild configure`` next to a
`qiproject.xml` without having to create a worktree in the parent directory.

When your project is standalone this just does not make sense

Do not use .ini files for persistent qitoolchain storage
---------------------------------------------------------


* Add a local feed

```
<toolchain name="linux64" />
  <feed name="linux64" url="ftp://kiwi/feeds/linux64.xml" />

  <packages>
    <package name="boost" version="1.48" />
    <package name="libevent" version="2.0" />
  </packages>

  <user>
    <added>
      <package name="foo" />
    </added>
    <removed>
      <package name="qt" />
    </removed>
  </user>
</toolchain>
```

* No need to store path, deduced with ``.local/share/qi/toolchains/<name>/<package>-<version>``

Add metadata in qitoolchain packages
-------------------------------------

At least

 * name
 * host  (or target when cross-compiling)


Rewrite Qt handling
--------------------

Right now using qt from qibuild is not obvious

The problems is that the code was written by making the assumption that qt was a package in a toolchain.

This is often not the case, especially when:

  * using qt from the system  (`apt-get install qt4-dev qt4-dev-tools`)
  * using qt from the qt SDK

Also, right now you have to do something like:
```
qi_add_optional_package(QT)

if(WITH_QT)

   include(qibuild/modules/qttools)

   qt4_moc_cpp(...)

endif()
```

It would be nice if: macros were always defined when qt is found

Also, now that qt5 is out, the modules should really be named `qt4_qtcore`, `qt4_qtgui` and so on


Make it easier to use 3rd party cmake module
----------------------------------------------


Say you find a `foo-config.cmake` somewhere... If you try to do:

```
find_package(FOO)

qi_create_bin(bar)

qi_use_lib(bar FOO)
```

This may or may not work: it depends of what the `foo-config.cmake` does:
`qi_use_lib` , `qi_stage_lib` expects some variables (`FOO_INCLUDE_DIRS`, `FOO_LIBRARIES`) to be
in the cache

It may be cleaner to add a `qi_export` function:

```
find_package(FOO)
qi_export(foo)
# works out of the box if foo follows CMake conventions


qi_export(foo
  LIBRARIES ${FOO_LIBRARY}
)
# can specify alternative variable names

```


Run `qibuild configure`, `qibuild make` in parallel
-----------------------------------------------------

This is in fact a bad idea for several reasons. Mostly because
there are easier and more effective ways to improve qibuild's performance:

* `qibuild configure` is slow because qibuild's cmake layer is slow. The bottleneck is
  `qi_use_lib`, so it's not a trivial fix ...

* `qibuild configure` should be able to NOT re-run `cmake` if a dependency has not changed, or
   at least not remove the cache ...

* I have no proof for this, but running several `qibuild make` in parallel, is probably slower
  than running `qibuld make -j8` for each depency in order

* qibuild source code is not designed to be use in a concurrent manner, (lots of functions are not
  thread-safe, or not re-entrant)
