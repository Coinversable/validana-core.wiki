The Validana Core contain the [basic functionality](Functions) for the Validana blockchain, such as generating private keys, the [transaction format](Transaction), the [block format](Block), functionality for signing and verifying them, functionality for processing transactions and interfaces for all the components. It is meant to be extended by programs wishing to work with the blockchain, such as the processor and the node.

You can also use it to generate a private key with its public key and address from the command line by running (from the folder the project was downloaded to): `yarn --silent keys` or `yarn --silent keysjson`. Alternately you can [generate keys in your browser](https://coinversable.github.io/validana-client/key.html).

For those wishing to extend the core (or node/processor) a list of common abbreviations:
* V = Validana
* tx = transaction
* ts = timestamp
* db = database
* proc = processor
* priv = private
* pub = public