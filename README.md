# ssp-arp
simpleSAMLphp Attribute Release Policy (SSP-ARP)

# SSP Attribute Release Policy (SSP-ARP)

1. AttributeLimit (lato IdP) verrà utilizzato per indicare tutti gli attributi supportati e rilasciabili da un IdP
2. AttributeLimit (lato SP) verrà utilizzato per filtrare gli attributi non necessari agli SP
3. Attraverso uno script, verrà generato un file "metadata/attributeFilterScripted/saml20-sp-remote-override.php" (necessario al modulo CIRRUS per eseguire il filtraggio degli attributi non necessari all'accesso delle risorse (isRequired='true'))
4. Manualmente potranno essere aggiunti ulteriori filtri (come attualmente facciamo per Shibboleth) in "metadata/attributeFilterCustom/saml20-sp-remote-override.php".
5. Di regola, ad ogni SP che non ha i RequestedAttribute con isRequired='true' viene rilasciato solo eduPersonScopedAffiliation e eduPersonTargetedID (se non è presente il NameIDFormat a "persistent"), o il persistent NameID (se è presente il NameIDFormat a "persistent"). Tutto da decidere via script.
6. Lo script deve essere sviluppato in Python prendendo in ingresso i metadata dei soli SP (idem, test ed eduGAIN).

```
/var/simplesamlphp
    ├── metadata
    │   ├── attributeFilterCustom
    │   │   └── saml20-sp-remote-override.php
    │   ├── attributeFilterScripted
    │   │   └── saml20-sp-remote-override.php
    │   ├── saml20-idp-hosted.php
```
