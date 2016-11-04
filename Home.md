Welcome to the m_tspace wiki!

<h1>1. installation</h1>

1.1 Download tsp98.f and prmtsp.f from http://aquarius.mp.es.osaka-u.ac.jp/~tspace/tspace_main/index.html

1.2 Place tsp98.f and prmtsp.f in the m_tspace/ directory. Now the directory looks like
<pre>
README.md  gen.f90    m_gen.f90    make_gen.f90  makefile  testmain.f90  tsp98.f
credit     genwy.f90  m_genwy.f90  make_wy.f90   prmtsp.f  tsp98.diff    wy.f90
</pre>
1.3 change compilers and compiler flags in 'makefile'.
1.4 make the library 'm_tsp.a'
<pre>
$ make
</pre>

Please check that the patch file is correctly applied.
<pre>
$ grep USE_GEN tsp98.f 
#define USE_GEN 1
#if USE_GEN
#if USE_GEN
#if USE_GEN
...
</pre>
If you can't find USE_GEN keywords in tsp98.f, it means that the patch file isn't correctly applied. Then 
<pre>
$ rm TSP_PATCHED
</pre>
and 'make' again.



<h1>This program is made for find_wy</h1>
