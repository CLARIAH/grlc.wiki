### Refresh rate of your github queries in grlc
**Q:** Hi, I just changed my uri's. Github sees the new URI's, but grlc doesn't. How long does it approximately take for grlc to 'refresh'?

**A:** grlc downloads queries from the https://raw.githubusercontent.com/, and there is some caching going on there. I think it is about 24 hours indeed. See [#67](https://github.com/CLARIAH/grlc/issues/67).

**Q:** Can I use grlc from Python?

**A:** Yes, see [this notebook](https://github.com/CLARIAH/grlc/blob/master/doc/notebooks/GrlcFromNotebook.ipynb)