# Installation Issues 

## The multiprocessing package
The multiprocessing package cannot be installed in [Python 3.8](https://github.com/pytorch/pytorch/issues/36515) onwards. 

From __Python 3.8__, multi-procesing package is a built-in module in Python, for further details, please consult this [page](https://docs.python.org/3/library/multiprocessing.html).  If you get the following error, please remove multi-processing from the __requirements.txt__ file

The following issue can reproduce the following error:

```
Installing: multiprocessing
Collecting multiprocessing
  Using cached multiprocessing-2.6.2.1.tar.gz (108 kB)
    ERROR: Command errored out with exit status 1:
     command: /usr/bin/python3 -c 'import sys, setuptools, tokenize; sys.argv[0] = '"'"'/tmp/pip-install-qkssfgdd/multiprocessing/setup.py'"'"'; __file__='"'"'/tmp/pip-install-qkssfgdd/multiprocessing/setup.py'"'"';f=getattr(tokenize, '"'"'open'"'"', open)(__file__);code=f.read().replace('"'"'\r\n'"'"', '"'"'\n'"'"');f.close();exec(compile(code, __file__, '"'"'exec'"'"'))' egg_info --egg-base /tmp/pip-install-qkssfgdd/multiprocessing/pip-egg-info
         cwd: /tmp/pip-install-qkssfgdd/multiprocessing/
    Complete output (6 lines):
    Traceback (most recent call last):
      File "<string>", line 1, in <module>
      File "/tmp/pip-install-qkssfgdd/multiprocessing/setup.py", line 94
        print 'Macros:'
              ^
    SyntaxError: Missing parentheses in call to 'print'. Did you mean print('Macros:')?
    ----------------------------------------
ERROR: Command errored out with exit status 1: python setup.py egg_info Check the logs for full command output.