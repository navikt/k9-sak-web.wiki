I k9-sak-web er det to behandlingspakker som benytter sig av forskjellige mikrofrontends. Disse er behandling-pleiepenger og behandling-utvidet-rett og blir implementert i motsvarende definisjon av ProsessSteg eller FaktaPanel (Ex: UtvidetRettMikrofrontendPanelDef eller MedisinskVilkarFaktaPanelDef2). Mikrofrontend blir initialisiert med gjennom komponenten MicroFrontend og med bruk av funksjonen renderXXXX som også blir definert i mikrofrontenden.

```
<MicroFrontend
      id={ID}
      jsSrc="/k9/xxx/app.js"
      stylesheetSrc="/k9/xxx/styles.css"
      noCache
      onReady={() =>
        initialiseringAvMikrofrontend(DataFraK9SakWeb)
      }
 />
```

## Mikrofrontends i bruk per behandling

### Pleiepenger sykt barn
 [Omsorgen for](https://github.com/navikt/omsorgen-for-frontend)
 [Uttak](https://github.com/navikt/psb-uttak-frontend)
 [Inntektsmelding](https://github.com/navikt/psb-inntektsmelding-frontend)
 [Etablert tilsyn](https://github.com/navikt/psb-etablert-tilsyn-frontend)
 [Medisinsk vilkår](https://github.com/navikt/medisinsk-vilkar-frontend)
 [Om barnet](https://github.com/navikt/psb-om-barnet-frontend)

### Pleiepenger i Livets Sluttfase
 [Uttak](https://github.com/navikt/psb-uttak-frontend)
 [Medisinsk vilkår](https://github.com/navikt/medisinsk-vilkar-frontend)

### Omsorgsdager (Utvidet rett)
 [Omsorgsdager](https://github.com/navikt/omsorgsdager-frontend)