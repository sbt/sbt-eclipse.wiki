=====================
Installing sbteclipse
=====================

sbteclipse is a plugin for `sbt`_ 0.11.3 and 0.12.0-Beta2. Please make sure that you are using a supported sbt release. In order to download and install sbt, please refer to the `sbt Getting Started Guide / Setup`_.

As sbteclipse is a plugin for sbt, it is installed like any other sbt plugin, that is by mere configuration. For details about using sbt plugins, please refer to the `sbt Getting Started Guide / Using Plugins`_. 

Most probably you can skip the details and just add sbteclipse to your global or local plugin definition. Global plugin are defined in a *plugins.sbt* file in the *~/.sbt/plugins/* directory and local plugins are defined in a *plugins.sbt* file in the *project/* folder of your project. 

In order to add the sbteclipse plugin to sbt 0.11.3, just add the below setting to the relevant plugin definition, paying attention to blank lines between settings::

  addSbtPlugin("com.typesafe.sbteclipse" % "sbteclipse-plugin" % "2.1.0-RC1")

For sbt 0.12.0-Beta2 you need::

  addSbtPlugin(
    "com.typesafe.sbteclipse" % "sbteclipse-plugin" % "2.1.0-RC1",
    sbtVersion = "0.12.0-Beta2"
  )

Attention: Make sure you use *sbteclipse-plugin*! There is also an artifact *sbteclipse-core*, which doesn't add the command *eclipse* automatically and is mainly meant for integration purpose.

After adding the sbteclipse plugin like this, you should either start sbt or, if it was already started, reload the current session by executing the *reload* command. If everything worked, you should have the new command *eclipse* available. Now read on about [[how to use sbteclipse|Using-sbteclipse]].

.. _`sbt`: http://github.com/harrah/xsbt/
.. _`sbt Getting Started Guide / Setup`: http://github.com/harrah/xsbt/wiki/Getting-Started-Setup
.. _`sbt Getting Started Guide / Using Plugins`: http://github.com/harrah/xsbt/wiki/Getting-Started-Using-Plugins
