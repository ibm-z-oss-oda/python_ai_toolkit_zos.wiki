The Python AI Toolkit for IBM z/OS (a.k.a "the Toolkit") is a library of packages that are used together with the 
[IBM Open Enterprise SDK for Python](https://www.ibm.com/products/open-enterprise-python-zos) to provide a runtime environment supporting AI and machine learning workloads on z/OS.  The SDK includes the Python interpreter and 
[pip package manager](https://pip.pypa.io/en/stable/getting-started/), which are the primary interfaces for interacting the packages of the Toolkit.  Through these interfaces, the Toolkit provides the common Python experience that users from other platforms will recognize.

z/OS system administrators manage software using 
[SMP/E (System Modification Program/Extended)](https://www.ibm.com/docs/en/zos/3.1.0?topic=zos-smpe), an essential tool that serves the same purpose as pip, but in a very different way.  The Python SDK is a no-cost component of z/OS, so it is installed and managed using SMP/E, like the other languages available on the platform.

The Toolkit is an offering that logically resides at the application layer of the software stack, and needs to be used and managed in a fundamentally different way.  Pip is a better choice for managing Python packages than SMP/E.  The key reasons for this are:
- Users often assemble Python packages into their own runtime environments called 
[virtual environments](https://docs.python.org/3/library/venv.html).  This requires them to gather packages at specific versions into local groupings that they can use to develop their applications, deploy into test environments, and isolate themselves from other users.  There is no equivalent function supported by the SMP/E tool.
- The Toolkit is not a monolithic offering, but an aggregation of more than 175 packages that continues to grow over time.  That means there are at least 175 upstream communities working on their code bases and making changes continuously.  New versions of member packages are being generated daily.  While it's not necessary that the Toolkit remains in instantaneous lockstep with these new versions, it does mean that the package management system be capable of updating individual packages rather than treating the Toolkit as a single entity.  SMP/E does not readily support this.
- User's don't Python code so much as they interact with the entire Python ecosystem.  This not only includes the language itself, but package management with an associated package index [(pypi)](https://pypi.org/), a system for requesting enhancements [(pep)](https://peps.python.org/), a style guide that is often mandatory for code submissions [(pep80](https://peps.python.org/pep-0008/),   
- We tried this already



## Integration with SPbD Process

## Same Goal, Different Means

## Package Signing and Hashing

## Storing and Curating Content in the Enterprise

## References