### Developers guide

#### Code review
To keep the code base maintainable and readable all code is developed using a similar coding style. It ensures:

The code is easy to maintain and understand. As a developer you'll sometimes find yourself thinking hmm, what is the code supposed to do here. It is important that you should be able to come back to code 5 months later and still quickly understand what it supposed to be doing. Also for other people that want to contribute it is necessary that they need to be able to quickly understand the code. Be that said, quick-and-dirty solutions might work in the short term, but we'll ban them from the code base to gain better long term quality.
With the code review process we ensure that at least two eyes looked over the code in hopes of finding potential bugs or errors (before they become bugs and errors). This also improves the overall code quality and makes sure that every developer knows to (largely) expect the same coding style.

#### Style guide
We primarily follow the [Google Python Style Guide](https://google-styleguide.googlecode.com/svn/trunk/pyguide.html). Various Timesketch specific additions/variations are:

* Quote strings as ' or """ instead of "
* Textual strings should be Unicode strings and hence defined as u'string'
Use the format() function instead of the %-way of formatting strings.
Use positional or parameter format specifiers with typing e.g. '{0:s}' or '{text:s}' instead of '{0}', '{}' or '{:s}'. If we ever want to have language specific output strings we don't need to change the entire codebase. It also makes is easier in determining what type every parameter is expected to be.
* Use "cls" as the name of the class variable in preference of "klass"
* When catching exceptions use "as exception:" not some alternative form like "as error:" or "as details:"
* Use textual pylint overrides e.g. "# pylint: disable=no-self-argument" instead of "# pylint: disable=E0213". For a list of overrides see: http://docs.pylint.org/features.html



