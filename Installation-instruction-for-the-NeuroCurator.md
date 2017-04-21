*   [Installation of Python 3.2, 3.3, or 3.4](https://www.python.org/downloads/) (Python 2 is not supported; PySide does not currently support versions 3.1 and 3.5)
*   [Installation of QT](http://doc.qt.io/qt-4.8/installation.html) (or just install package python3-pyside on Ubuntu-like workstations; might also require installing the qt-sdk package)
*   [Installation of PIP](http://pip.readthedocs.org/en/stable/installing/) (or package python3-pip on Ubuntu-like workstations)
*   [Installation of pdftotext](http://superuser.com/a/286989/342014) (installed by default on many Linux distribution)
*   You will also probably need to [download and install cmake](https://cmake.org/download/) for the compilation of PySide, if it is not already available on your system.
*   Installation of Python packages: If you have sudo privileges you can install those through "sudo pip3 install _package1 package2 ... packageN_". Else, proceed in user space "pip3 install --user _package1 package2 ... packageN_". The curator need the installation of the following packages:  

    *   PySide
    *   numpy
    *   parse
    *   metapub
    *   pyzotero
    *   GitPython
    *   SPARQLWrapper
    *   biopython
    *   beautifulsoup4
    *   quantities
    *   wand
    *   nat

<table class="wysiwyg-macro" data-macro-name="code" data-macro-id="a32c71a9-a85d-47da-be48-eaf9020cc1e0" data-macro-parameters="language=bash" data-macro-schema-version="1" style="background-image: url(/project/spaces/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGU6bGFuZ3VhZ2U9YmFzaH0&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT">

<tbody>

<tr>

<td class="wysiwyg-macro-body">

<pre>pip3 install --user PySide numpy parse metapub pyzotero GitPython SPARQLWrapper biopython beautifulsoup4 quantities wand nat</pre>

</td>

</tr>

</tbody>

</table>

*   Get a copy of the Curator source code using GIT ( git clone [https://bbpteam.epfl.ch/reps/user/oreilly/curator_app](https://bbpteam.epfl.ch/reps/user/oreilly/curator_app) )

<table class="wysiwyg-macro" data-macro-name="code" data-macro-id="afd5243a-85fb-4dd4-a8cd-32377dfadb55" data-macro-parameters="language=bash" data-macro-schema-version="1" style="background-image: url(/project/spaces/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGU6bGFuZ3VhZ2U9YmFzaH0&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT">

<tbody>

<tr>

<td class="wysiwyg-macro-body">

<pre>git clone ssh://bbpcode.epfl.ch/project/proj55/curator_app</pre>

</td>

</tr>

</tbody>

</table>

*   The metapub package is currently being ported to Python 3\. Pending the release of an official py3k compatible version, following supplementary steps are necessary (replace [SITE_PACKAGES_PATH] by the path of your site-packge folder, e.g.,

    /Library/Frameworks/Python.framework/Versions/3.4/lib/python3.4/site-packages/ on my Mac OS setup) :

<table class="wysiwyg-macro" data-macro-name="code" data-macro-id="136b3b66-b864-4ae1-a133-9f38ec2ec736" data-macro-parameters="language=bash" data-macro-schema-version="1" style="background-image: url(/project/spaces/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGU6bGFuZ3VhZ2U9YmFzaH0&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT">

<tbody>

<tr>

<td class="wysiwyg-macro-body">

<pre>hg clone https://nthmost@bitbucket.org/metapub/metapub
cd metapub
sudo mv metapub [SITE_PACKAGES_PATH]
sudo 2to3 -w [SITE_PACKAGES_PATH]/metapub
sudo 2to3 -w [SITE_PACKAGES_PATH]/eutils</pre>

</td>

</tr>

</tbody>

</table>

*   On my Mac OS laptop, I also had to do the following step ([based on this stackoverflow post](http://stackoverflow.com/a/25671015/1825043)) :

<table class="wysiwyg-macro" data-macro-name="code" data-macro-id="1b2d52bb-c051-40db-9ee7-9e49cd08327a" data-macro-schema-version="1" style="background-image: url(/project/spaces/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT">

<tbody>

<tr>

<td class="wysiwyg-macro-body">

<pre>DYLD_LIBRARY_PATH=/Library/Frameworks/Python.framework/Versions/3.4/lib/python3.4/site-packages/PySide/
export DYLD_LIBRARY_PATH</pre>

</td>

</tr>

</tbody>

</table>

These lines can be added at the end of your .bash_profile file (located in your home directory) for convenience.

*   Start the curator

<table class="wysiwyg-macro" data-macro-name="code" data-macro-id="c35fdb24-41d4-4543-8154-10a67bc4b15c" data-macro-parameters="language=bash" data-macro-schema-version="1" style="background-image: url(/project/spaces/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGU6bGFuZ3VhZ2U9YmFzaH0&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT">

<tbody>

<tr>

<td class="wysiwyg-macro-body">

<pre>cd curator_app
python ./main.py</pre>

</td>

</tr>

</tbody>

</table>