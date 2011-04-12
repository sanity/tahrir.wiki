Tahrir has a layered threat model.  The initial public release of Tahrir will have a relatively modest model, but subsequent releases will address increasingly sophisticated threats.

### Initial release: Censor threat model while Tahrir remains obscure

The threat in this case is an adversary that primarily wishes to prevent communication on Tahrir.  Given specific IP addresses they can prevent communication to and from those addresses, but their willingness to expend effort specific to Tahrir is limited due to Tahrir's obscurity relative to more popular protocols.  It is assumed that if such IP addresses can be harvested from a central location (as with Tor), they will do-so.

This adversary will not attempt a large-scale sybil attack on the Tahrir network, either for the purpose of harvesting the IP addresses of Tahrir peers, nor for the purpose of identifying the publishers of Tahrir data.

This adversary may try to identify the real identities of microblog authors on Tahrir, however they will not do so through sophisticated statistical analysis over long periods of time of data gathered from significant numbers of subverted Tahrir nodes.