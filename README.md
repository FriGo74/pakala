Pakala
======

[![CI](https://github.com/FriGo74/pakala/actions/workflows/ci.yml/badge.svg)](https://github.com/FriGo74/pakala/actions/workflows/ci.yml)
[![PyPI](https://badge.fury.io/py/pakala.svg)](https://pypi.python.org/pypi/pakala)

> **Community-maintained fork.** This is a fork of the original
> [palkeo/pakala](https://github.com/palkeo/pakala), unmaintained since 2022.
> This fork keeps the original **GPL-3.0** license and authorship intact and
> revives it for current Python (3.8–3.13) and the current symbolic-execution
> stack. The original pinned `claripy==8.19`, `web3==5.3`, `py-evm==0.3.0a12`
> (uninstallable / broken on modern Python); this fork ports the code to:
> - **web3 v6+** — the snake_case method rename (`toWei`→`to_wei`,
>   `getCode`→`get_code`, …).
> - **claripy 9+** — `BV.swap_args()`→`make_like()`, `ast.replace()`→
>   `claripy.replace()`, `claripy.ast.base.*`→`claripy.ast.*`, plus a fix for
>   symbolic `keccak` of empty input (0-width BV comparison).
>
> All 141 tests pass on Python 3.13/3.14. The scanner API/CLI are unchanged;
> the fork remains open under GPL-3.0.

<img align="right" src="https://www.palkeo.com/en/_images/pakala-mani-sona.svg.png">

*"ilo Pakala li pakala e mani sona"*

* Pakala is a tool to search for exploitable bugs in Ethereum smart contracts.
* Pakala is a symbolic execution engine for the Ethereum Virtual Machine.

The intended public for the tool are security researchers interested by Ethereum / the EVM.

Installation
------------

```
pip3 install pakala
```

It works only with python 3.

Usage
-----

Let's look at [0xeBE6c7a839A660a0F04BdF6816e2eA182F5d542C](http://eveem.com/code/0xeBE6c7a839A660a0F04BdF6816e2eA182F5d542C):
it has a ``transfer(address _to, uint256 _value)`` function. It is supposedly protected by a ``require(call.value - _value) >= 0``
but that condition always holds because we are substracting two unsigned integers, so the result is also an unsigned integer.

Let's scan it:

```
pakala 0xeBE6c7a839A660a0F04BdF6816e2eA182F5d542C --force-balance="1 ether"
```

The contract balance being 0, we won't be able to have it send us some ethers.
So we override the balance to be 1 ETH: then it has some "virtual" money to send us.

The tool with tell you a bug was found, and dump you a path of "states". Each
state corresponds to a transaction, with constraints that needs to be respected
for that code path to be taken, storage that has been read/written...

Advice: look at ``calldata[0]`` in the constraints to see the function signature for each transaction.

See ``pakala help`` for more complete usage information.

How does it works? What does it do?
-----------------------------------

See the [introductory article](https://www.palkeo.com/projets/ethereum/pakala.html) for more information and a demo.

In a nutshell:

* It's very good at finding simple bugs in simple contracts.
* The false-positive rate is very low. If it flags your contract it's likely people can drain it.
* It can exploit non-trivial bugs requiring to overwrite some storage keys with others (array size underflow...), has a good
  modeling of cryptographic hashes, and support chaining multiple transactions.

However, It only implements an "interesting" subset of the EVM. It doesn't handle:

* gas,
* precompiles,
* or a contract interacting with other contracts (DELEGATECALL, STATICCALL...).

This means that CALL support is limited to sending ethers. Other tools like Manticore can do that much better, and the focus for
Pakala was offensive vulnerability scanning of contracts *en masse*.

