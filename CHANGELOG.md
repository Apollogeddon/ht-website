# Changelog

## [1.5.4](https://github.com/Apollogeddon/ht-website/compare/v1.5.3...v1.5.4) (2027-01-01)


### Bug Fixes

* **deps:** bump astro from 7.5.2 to 7.5.3 in the dependencies group ([#182](https://github.com/Apollogeddon/ht-website/issues/182)) ([8c78797](https://github.com/Apollogeddon/ht-website/commit/8c78797a2e55cc2abb0a5f2b162ea72e433770d0))
* **deps:** bump astro from 7.5.3 to 7.5.4 in the dependencies group ([#183](https://github.com/Apollogeddon/ht-website/issues/183)) ([1e5f137](https://github.com/Apollogeddon/ht-website/commit/1e5f137b54aedc39c6b1aa913cdfc29567585957))
* **deps:** bump es-toolkit from 1.52.0 to 1.54.0 ([#181](https://github.com/Apollogeddon/ht-website/issues/181)) ([bd454fa](https://github.com/Apollogeddon/ht-website/commit/bd454fa26210da6035b0df3c537e5b140d9fc4b1))
* **deps:** bump minimatch from 11.0.9 to 11.0.10 ([#177](https://github.com/Apollogeddon/ht-website/issues/177)) ([971c73d](https://github.com/Apollogeddon/ht-website/commit/971c73d22481c67c2bac7f5a59c87ae6a9c800c6))
* **deps:** bump qs from 6.16.0 to 6.16.2 ([#176](https://github.com/Apollogeddon/ht-website/issues/176)) ([39c1270](https://github.com/Apollogeddon/ht-website/commit/39c12701fff3710bc602b5ce1bfc40630070ee18))
* **deps:** bump the dependencies group across 1 directory with 4 updates ([#179](https://github.com/Apollogeddon/ht-website/issues/179)) ([6330289](https://github.com/Apollogeddon/ht-website/commit/6330289128f24a12b7779233b52c3281f47f11ab))
* **deps:** bump the dependencies group across 1 directory with 9 updates ([#175](https://github.com/Apollogeddon/ht-website/issues/175)) ([6789598](https://github.com/Apollogeddon/ht-website/commit/678959860e431692b998313efc3d5ae3f1634725))
* **deps:** bump the dependencies group with 3 updates ([#163](https://github.com/Apollogeddon/ht-website/issues/163)) ([8215f7d](https://github.com/Apollogeddon/ht-website/commit/8215f7dcd63616fd555e085b8fe47232f31ea672))
* **deps:** bump the dependencies group with 4 updates ([#180](https://github.com/Apollogeddon/ht-website/issues/180)) ([39f3992](https://github.com/Apollogeddon/ht-website/commit/39f3992476fcc373a385aad1abd98f85d7d0b4c4))
* **deps:** patch vulnerabilities via osv-scanner ([5fd2c68](https://github.com/Apollogeddon/ht-website/commit/5fd2c68df935a8110573b0545e87ff9e796ba634))

## [1.5.3](https://github.com/Apollogeddon/ht-website/compare/v1.5.2...v1.5.3) (2026-10-17)


### Bug Fixes

* take forgejs 7.0.0 and drop the /about redirect to /profiles ([#160](https://github.com/Apollogeddon/ht-website/issues/160)) ([8cd23b7](https://github.com/Apollogeddon/ht-website/commit/8cd23b7ff34571ac9cfaaff0656bb135d6a4c8a4))

## [1.5.2](https://github.com/Apollogeddon/ht-website/compare/v1.5.1...v1.5.2) (2026-10-16)


### Bug Fixes

* **deps:** bump @apollogeddon/forgejs ([#149](https://github.com/Apollogeddon/ht-website/issues/149)) ([39e9080](https://github.com/Apollogeddon/ht-website/commit/39e9080b3b490ae1bf3865ccbcc1f5ccc5de470b))
* **deps:** bump the dependencies group with 2 updates ([#148](https://github.com/Apollogeddon/ht-website/issues/148)) ([c307468](https://github.com/Apollogeddon/ht-website/commit/c30746838bb89913570ddd392b981b6e2d6cc217))
* fail the build on any markdown-like file the glob would drop, whatever its case ([#153](https://github.com/Apollogeddon/ht-website/issues/153)) ([4d88db1](https://github.com/Apollogeddon/ht-website/commit/4d88db145a4675e27b1b281ab83638c3dd61f0a5))
* review 4 findings (404 canonical, MDX and front matter, heroImage, sibling naming) ([#151](https://github.com/Apollogeddon/ht-website/issues/151)) ([6c41c69](https://github.com/Apollogeddon/ht-website/commit/6c41c69298f8769bf63d442fa5f63d60308d32c2))
* settle the contact form on a hung send, gate merges on Lighthouse, align with siblings ([#147](https://github.com/Apollogeddon/ht-website/issues/147)) ([006233d](https://github.com/Apollogeddon/ht-website/commit/006233d04cd4700d4238e4cc6f071fdbc13949f4))

## [1.5.1](https://github.com/Apollogeddon/ht-website/compare/v1.5.0...v1.5.1) (2026-10-12)


### Bug Fixes

* **trusted-by:** stop the rotation's timer when the client router swaps the page out ([#145](https://github.com/Apollogeddon/ht-website/issues/145)) ([14675f3](https://github.com/Apollogeddon/ht-website/commit/14675f380e356f5b999e4a3c643d478526d8158c))

## [1.5.0](https://github.com/Apollogeddon/ht-website/compare/v1.4.0...v1.5.0) (2026-10-11)


### Features

* **seo:** add a sitemap and a robots.txt that points at it ([5cc6952](https://github.com/Apollogeddon/ht-website/commit/5cc69523d00df137716cf2b120453079d47c5753))
* **seo:** give every page Open Graph and Twitter cards and the business JSON-LD ([cd6d556](https://github.com/Apollogeddon/ht-website/commit/cd6d5565a8552c9ca807c99381140746a8e04e4f))
* **seo:** sitemap, robots.txt, share cards, JSON-LD and Lighthouse CI ([92a9186](https://github.com/Apollogeddon/ht-website/commit/92a91865a4ce8666ed5d14a94e37dc19a6f35fb3))


### Bug Fixes

* **a11y:** give the testimonial carousel's dots 24px touch targets ([34669bf](https://github.com/Apollogeddon/ht-website/commit/34669bf10943ea8a624fb4754243f5bfd1b53b0d))

## [1.4.0](https://github.com/Apollogeddon/ht-website/compare/v1.3.7...v1.4.0) (2026-10-11)


### Features

* **design:** arch watermark, soft section bands, paper grain and gentle hero animation ([b83455e](https://github.com/Apollogeddon/ht-website/commit/b83455e255864e515b826db02efe5c316ad4db9b))
* **design:** bring back the growth chart in Why Choose Us ([5d23d0a](https://github.com/Apollogeddon/ht-website/commit/5d23d0a5b7ace69aea64d469b25c1c14f86cfd93))
* **design:** hero with Tina's portrait, one orange, lighter testimonial and logo-arch graphic ([6751512](https://github.com/Apollogeddon/ht-website/commit/6751512b165a03b588f5daf554f7961426cb56a2))
* **design:** put the hero's logo mark above the text on mobile ([342f000](https://github.com/Apollogeddon/ht-website/commit/342f000c1c30e93ad4ac968b0a5efed74a9aaaca))
* **design:** refresh layout, colour and graphics ([c6e8b77](https://github.com/Apollogeddon/ht-website/commit/c6e8b775d4715fa08fe466825df7752424a7a67d))
* **design:** show the hero's logo mark on its own, without the panel ([e7f703c](https://github.com/Apollogeddon/ht-website/commit/e7f703cc6a0b91ced6f55e4d0e4d8ff8860b8540))
* **design:** show the logo mark in the hero instead of a photo ([6c41e85](https://github.com/Apollogeddon/ht-website/commit/6c41e854359d3c88bf975dadcae2c82800449578))

## [1.3.7](https://github.com/Apollogeddon/ht-website/compare/v1.3.6...v1.3.7) (2026-10-10)


### Bug Fixes

* **deps:** bump forgejs to 4.0.0 and let Dependabot update it ([3cf1f6f](https://github.com/Apollogeddon/ht-website/commit/3cf1f6f7e1deacbc53617235247b799261273642))
* **deps:** bump forgejs to 4.0.0, which bundles with tsdown instead of tsup ([868a0d4](https://github.com/Apollogeddon/ht-website/commit/868a0d46f6bd1282e541c4ab02f675e91a9c4d30))

## [1.3.6](https://github.com/Apollogeddon/ht-website/compare/v1.3.5...v1.3.6) (2026-10-10)


### Bug Fixes

* **deps:** override katex to a patched version ([#131](https://github.com/Apollogeddon/ht-website/issues/131)) ([953cd3b](https://github.com/Apollogeddon/ht-website/commit/953cd3bd730570b81b4ac21fbe2280e091c0a184))

## [1.3.5](https://github.com/Apollogeddon/ht-website/compare/v1.3.4...v1.3.5) (2026-10-10)


### Bug Fixes

* **a11y:** give white text on brand colour enough contrast in dark mode ([0f77620](https://github.com/Apollogeddon/ht-website/commit/0f77620122492534fe68d829e6f2f7ab98338887))
* **a11y:** keyboard submenu, mobile menu focus, theme toggle state, no-JS content ([09e29c7](https://github.com/Apollogeddon/ht-website/commit/09e29c791f8c549d5236d7c280659fcdb4455298))
* **a11y:** let Tab reach the About Us submenu straight away ([6776f07](https://github.com/Apollogeddon/ht-website/commit/6776f07a9e0ee4f4965b5dd04881a53bc82c9e0f))
* **blog:** format dates in UTC and mark them up as &lt;time&gt; ([6fa69b7](https://github.com/Apollogeddon/ht-website/commit/6fa69b7c05b5bd5b118191bdfadc469c697c8a21))
* **build:** only require the Web3Forms key when building ([a4e01ca](https://github.com/Apollogeddon/ht-website/commit/a4e01ca73ac8b895f6d2f025e4a24f5c05f4e554))
* **build:** only require the Web3Forms key when building ([5f5b8af](https://github.com/Apollogeddon/ht-website/commit/5f5b8af674455f90d4ecc869e60ad5370e119e84))
* contact form robustness, dark-mode contrast, keyboard access and real tests ([cd115a8](https://github.com/Apollogeddon/ht-website/commit/cd115a8319624a8ce77c5978c74df33edede3ec7))
* **contact:** make the form fail loudly, work without JavaScript and report clearly ([b3acd09](https://github.com/Apollogeddon/ht-website/commit/b3acd09f9c84b236dc358e16cdf99cbab48ab83a))
* **deps:** bump astro from 7.2.8 to 7.3.6 in the dependencies group ([#125](https://github.com/Apollogeddon/ht-website/issues/125)) ([0ad9912](https://github.com/Apollogeddon/ht-website/commit/0ad99129939bc18867c0bad29fc83114f5c0500e))
* **deps:** bump fast-uri from 3.1.2 to 3.1.4 ([be44c4a](https://github.com/Apollogeddon/ht-website/commit/be44c4a3441a3caa26d5cbc18b208f01bcf93dea))
* **deps:** bump fast-uri from 3.1.2 to 3.1.4 ([8593b02](https://github.com/Apollogeddon/ht-website/commit/8593b021dc04341e58d054c3bc19afe50026da6c))
* **deps:** bump linkify-it from 5.0.1 to 5.0.2 ([6a13cbf](https://github.com/Apollogeddon/ht-website/commit/6a13cbf7ab4dba9fcee83e0396b27fc2a06dfcef))
* **deps:** bump linkify-it from 5.0.1 to 5.0.2 ([e22f032](https://github.com/Apollogeddon/ht-website/commit/e22f0322caaf47783cd9fb13e21b9aeae8c7b23f))
* **deps:** bump svgo from 4.0.1 to 4.0.2 ([16ec53a](https://github.com/Apollogeddon/ht-website/commit/16ec53a747b530ce3947660de8986b8f7ecb0e97))
* **deps:** bump svgo from 4.0.1 to 4.0.2 ([eb99597](https://github.com/Apollogeddon/ht-website/commit/eb995970fa44b541a67aebbff9ddba58aaee2026))
* **deps:** bump the dependencies group across 1 directory with 2 updates ([d0ce919](https://github.com/Apollogeddon/ht-website/commit/d0ce919dd1683c673b8e9f929382715f15257918))
* **deps:** bump the dependencies group across 1 directory with 2 updates ([7c335b1](https://github.com/Apollogeddon/ht-website/commit/7c335b16ee9819c5f6efa3d1103ccea4a40b88ba))
* **deps:** bump the dependencies group across 1 directory with 4 updates ([8b5f688](https://github.com/Apollogeddon/ht-website/commit/8b5f6884695937597a8fc2ac496ccc1a94ff26c0))
* **deps:** bump the dependencies group across 1 directory with 4 updates ([598ef87](https://github.com/Apollogeddon/ht-website/commit/598ef87b0b4e722c6b6aa0208790785e27aac72f))
* **deps:** bump the dependencies group across 1 directory with 4 updates ([cb68920](https://github.com/Apollogeddon/ht-website/commit/cb68920d21afdcae0c432ad0b2e0bc31c8c40171))
* **deps:** bump the dependencies group across 1 directory with 4 updates ([0cdc646](https://github.com/Apollogeddon/ht-website/commit/0cdc646970ca6605d28305c82f174cdce77f21ef))
* **deps:** patch vulnerabilities via osv-scanner ([4ac76ec](https://github.com/Apollogeddon/ht-website/commit/4ac76ec133b96277a5283d143493ed05619d4be5))
* **deps:** patch vulnerabilities via osv-scanner ([794ab7f](https://github.com/Apollogeddon/ht-website/commit/794ab7f223c3e3664d05975136d34096ee6a1f55))
* **deps:** patch vulnerabilities via osv-scanner ([9345eca](https://github.com/Apollogeddon/ht-website/commit/9345eca6d0ce8b626855ca7536aa43d11d8c6e88))
* **deps:** update Astro to 7 and the remaining dependencies ([#123](https://github.com/Apollogeddon/ht-website/issues/123)) ([0ba4bf3](https://github.com/Apollogeddon/ht-website/commit/0ba4bf3f6745666b957791f35af9992916ab7774))

## [1.3.4](https://github.com/Apollogeddon/ht-website/compare/v1.3.3...v1.3.4) (2026-06-14)


### Bug Fixes

* enhance spam protection with autocomplete and accessibility attributes ([08c5023](https://github.com/Apollogeddon/ht-website/commit/08c5023af9c1649801e12fb74c0082cf73f2dbe0))

## [1.3.3](https://github.com/Apollogeddon/ht-website/compare/v1.3.2...v1.3.3) (2026-06-14)


### Bug Fixes

* update favicon paths and replace SVG with new design ([143b02b](https://github.com/Apollogeddon/ht-website/commit/143b02b828048b73e14ac99943cae1681e46d7a1))

## [1.3.2](https://github.com/Apollogeddon/ht-website/compare/v1.3.1...v1.3.2) (2026-06-14)


### Bug Fixes

* removed unused dependencies and clean up icon paths ([8378d33](https://github.com/Apollogeddon/ht-website/commit/8378d33402c567be0dfe3147446c7607ca7fdf0f))
* update @apollogeddon/forgejs to version 2.3.2 ([b01e701](https://github.com/Apollogeddon/ht-website/commit/b01e70188db60a5082ead02ec687b869a2eaa833))
* update permissions to allow write access for contents in workflow ([a5a9e91](https://github.com/Apollogeddon/ht-website/commit/a5a9e91ffc024f1ab6ee1cea7aabb94253310616))

## [1.3.1](https://github.com/Apollogeddon/ht-website/compare/v1.3.0...v1.3.1) (2026-06-14)


### Bug Fixes

* correct to aus spelling for all content ([cf27ae9](https://github.com/Apollogeddon/ht-website/commit/cf27ae99394635d0eafb3c2b02e76f3cbda287e8))
* unify CTA sections and improve mobile layout for the contacts page ([723161a](https://github.com/Apollogeddon/ht-website/commit/723161a646b669d680bc0406e3c25cdfac8a274b))

## [1.3.0](https://github.com/Apollogeddon/ht-website/compare/v1.2.5...v1.3.0) (2026-06-13)


### Features

* add external image assets ([040678c](https://github.com/Apollogeddon/ht-website/commit/040678c6d69b06808110face97d065c19c7c8e42))
* add standalone profiles page and dynamic solution detail routes ([e6b9bda](https://github.com/Apollogeddon/ht-website/commit/e6b9bdaa762dde338ebbf4a24fa40c97d6fc5d9a))
* add Web3Forms integration for contact form submissions ([fba951d](https://github.com/Apollogeddon/ht-website/commit/fba951d1f1cfe95e425440f917df6ceb09b1334a))
* implement reusable Button and Quote, refactor contact and profiles with new components ([91b6f53](https://github.com/Apollogeddon/ht-website/commit/91b6f53bb6377a72cf58e936dd48870646b8bab5))
* integrate images across pages and update Avatar, FeatureSection, QuotesSection, TrustedBy ([6a92e4b](https://github.com/Apollogeddon/ht-website/commit/6a92e4b215bbfb8d0a14c85685521c0b9b395e93))
* replace logo PNG with potrace-traced SVG with dark/light mode support ([26be213](https://github.com/Apollogeddon/ht-website/commit/26be21382a65e6cc103b82a2fc6b489606ea657e))


### Bug Fixes

* **deps:** bump the dependencies group across 1 directory with 7 updates ([47192bb](https://github.com/Apollogeddon/ht-website/commit/47192bb28c900646c9f18684a3c0eab2dbd7f699))
* **deps:** bump the dependencies group across 1 directory with 7 updates ([971437a](https://github.com/Apollogeddon/ht-website/commit/971437a3caa1477b47b17e68c0b463b32ca39270))
* tighten header contrast ratio and update e2e tests for new routes ([eb124dd](https://github.com/Apollogeddon/ht-website/commit/eb124dd74eb085f143a85018b265676a456a8937))
* update content in consts and remove placeholder text in profiles and solutions pages ([811760e](https://github.com/Apollogeddon/ht-website/commit/811760e4eabb7a8e0ee8b199f98773070ec029e0))
* update pagesToCheck to replace '/about' with '/profiles' ([42f6c3c](https://github.com/Apollogeddon/ht-website/commit/42f6c3c344d5f600aed067556a00b83be1820d2f))

## [1.2.5](https://github.com/Apollogeddon/ht-website/compare/v1.2.4...v1.2.5) (2026-05-27)


### Bug Fixes

* **deps:** bump the dependencies group across 1 directory with 8 updates ([f806908](https://github.com/Apollogeddon/ht-website/commit/f80690898d00920213e0dec639b4bb168105be57))
* **deps:** bump the dependencies group across 1 directory with 8 updates ([0dd134b](https://github.com/Apollogeddon/ht-website/commit/0dd134bbed2b405188f629da11a2e6e5b866f5ab))

## [1.2.4](https://github.com/Apollogeddon/ht-website/compare/v1.2.3...v1.2.4) (2026-05-24)


### Bug Fixes

* bumped dependencies, updated workflows, and redid config ([4d71a34](https://github.com/Apollogeddon/ht-website/commit/4d71a34d9f67fd832cc31fd672f3a6716612aadd))
* fixed issues with the a11y test cases based on recent changes ([c6c3243](https://github.com/Apollogeddon/ht-website/commit/c6c324371db3b98bb43e410aa451a1545da86f89))

## [1.2.3](https://github.com/Apollogeddon/ht-website/compare/v1.2.2...v1.2.3) (2026-05-23)


### Bug Fixes

* cleaned up the ui content ([cf0099f](https://github.com/Apollogeddon/ht-website/commit/cf0099fa9d12b43d94085d449356c6622b97d566))
* updated the tags for the workflows ([6c5d8c4](https://github.com/Apollogeddon/ht-website/commit/6c5d8c406b0964fec10331857d6b89e4b5afdaac))

## [1.2.2](https://github.com/Apollogeddon/ht-website/compare/v1.2.1...v1.2.2) (2026-05-23)


### Bug Fixes

* bumped deps, and fixed conflicts ([a6563f7](https://github.com/Apollogeddon/ht-website/commit/a6563f7739610cc46d4c523cfe23a6a85211a402))

## [1.2.1](https://github.com/Apollogeddon/ht-website/compare/v1.2.0...v1.2.1) (2026-05-23)


### Bug Fixes

* updated to use the website workflow ([f0f8a4b](https://github.com/Apollogeddon/ht-website/commit/f0f8a4ba2e7d84bc91b2d78ff854b7fb65522071))

## [1.2.0](https://github.com/Apollogeddon/ht-website/compare/v1.1.2...v1.2.0) (2026-05-23)


### Features

* add new UI components ([b22189e](https://github.com/Apollogeddon/ht-website/commit/b22189ea30e987f559cb51c009c357f57b876667))
* modernise pages with new components and layout ([671903d](https://github.com/Apollogeddon/ht-website/commit/671903d762d96d15b3390a8c692c3dc6128363d8))
* rebuild design system with CSS component classes ([5608b27](https://github.com/Apollogeddon/ht-website/commit/5608b27575d790d171e4eee933289f0e40c48e11))


### Bug Fixes

* added env for type check astro ([95489c5](https://github.com/Apollogeddon/ht-website/commit/95489c573528fa78437cf5172d33de40d0f80413))
* bumped forgejs library ([d94bede](https://github.com/Apollogeddon/ht-website/commit/d94bedea0ebfdf717d7a0e0df69789c88a7f65d7))
* bumped the forgejs library ([6478408](https://github.com/Apollogeddon/ht-website/commit/6478408835ba47618675e9c8b35cc3482eb7bb60))
* corrected issues with css tagging for dark/light mode ([a2debd6](https://github.com/Apollogeddon/ht-website/commit/a2debd66c468d6441f09040292d7916e11d5aae3))
* **deps:** bump @biomejs/biome in the dependencies group ([73a4d0e](https://github.com/Apollogeddon/ht-website/commit/73a4d0ee1bd7241d68796e5a4fc4472738300f67))
* **deps:** bump @biomejs/biome in the dependencies group ([b2f31c2](https://github.com/Apollogeddon/ht-website/commit/b2f31c2c746a324af7df08e2056b81a9e83cc493))
* **deps:** bump @biomejs/biome in the dependencies group ([760251f](https://github.com/Apollogeddon/ht-website/commit/760251f4075956dc4d6181ab653d15d4171549bd))
* **deps:** bump @playwright/test in the dependencies group ([aaef7e0](https://github.com/Apollogeddon/ht-website/commit/aaef7e018ed7a9201d902728e8be3512f349d8a1))
* **deps:** bump @types/node in the dependencies group ([b10be79](https://github.com/Apollogeddon/ht-website/commit/b10be79989e255619792bdb9ad4a6a95d718b77c))
* **deps:** bump @types/node in the dependencies group ([761af83](https://github.com/Apollogeddon/ht-website/commit/761af8399d56c6db0c1c2097a8f3681604e48031))
* **deps:** bump @types/node in the dependencies group ([7999b42](https://github.com/Apollogeddon/ht-website/commit/7999b42d3abd4ad2884a2d329b8adf2d3527a0c1))
* **deps:** bump @types/node in the dependencies group ([ec41be0](https://github.com/Apollogeddon/ht-website/commit/ec41be0ffca3a17e3f39908745d5da98c3062a40))
* **deps:** bump @types/node in the dependencies group ([b7eb3d1](https://github.com/Apollogeddon/ht-website/commit/b7eb3d14f0062b1ba2c6d93527255f9b5ff8b4b8))
* **deps:** bump @types/react in the dependencies group ([b41171a](https://github.com/Apollogeddon/ht-website/commit/b41171a80e52e742e46432ef0b250d4154217a3c))
* **deps:** bump the dependencies group across 1 directory with 4 updates ([15b9f9c](https://github.com/Apollogeddon/ht-website/commit/15b9f9c1161d185d5a2b875dbb7b5f8498c35061))
* **deps:** bump the dependencies group across 1 directory with 5 updates ([6155cb3](https://github.com/Apollogeddon/ht-website/commit/6155cb394ca1f11eb83ff34287178e1816f5ef2f))
* **deps:** bump the dependencies group with 2 updates ([0c8a284](https://github.com/Apollogeddon/ht-website/commit/0c8a2847780db5069ef59552c29f547a0cff9122))
* **deps:** bump the dependencies group with 2 updates ([e5c3cb1](https://github.com/Apollogeddon/ht-website/commit/e5c3cb116d7b6da80dc41f39fd252d46f0c004b2))
* **deps:** bump the dependencies group with 2 updates ([4062194](https://github.com/Apollogeddon/ht-website/commit/40621940a9ae0be6e13459b920e88add2c1504e8))
* **deps:** bump the dependencies group with 2 updates ([e8a22ad](https://github.com/Apollogeddon/ht-website/commit/e8a22ad71ab980c46efc22acdbe106ae0f5140e9))
* **deps:** bump the dependencies group with 2 updates ([6b7e0d4](https://github.com/Apollogeddon/ht-website/commit/6b7e0d455488f1bdb291832895888ed70a4239b5))
* **deps:** bump the dependencies group with 2 updates ([bdaa454](https://github.com/Apollogeddon/ht-website/commit/bdaa454ae2641419bed3489e525b3439f356ae0b))
* fixed the rendering issues with the md based blogs ([19ec5d2](https://github.com/Apollogeddon/ht-website/commit/19ec5d2416b9d3a52b2f771fbb96d57666d6c81e))
* lint, tests, and accessibility ([22b74d7](https://github.com/Apollogeddon/ht-website/commit/22b74d7cce3a547e371550315a431084ea2d589f))
* overhaul dark/light theme toggle ([0e80806](https://github.com/Apollogeddon/ht-website/commit/0e80806bf2bd15cc3a0f9f180787c0cd3e1a4ee4))
* updated ci to use the forgejs workflows ([ea54dcd](https://github.com/Apollogeddon/ht-website/commit/ea54dcdc418fef2545bfd9090796ed65f08f7aa9))
* updated the colour contrast for testing ([e515a0b](https://github.com/Apollogeddon/ht-website/commit/e515a0b6364dcf05650d1bacd659be4951b9aa8e))

## [1.1.2](https://github.com/Apollogeddon/ht-website/compare/v1.1.1...v1.1.2) (2026-01-29)


### Bug Fixes

* **deps:** bump astro from 5.16.16 to 5.17.1 in the dependencies group ([8f5e8b1](https://github.com/Apollogeddon/ht-website/commit/8f5e8b1b1010f07d0dbc4332525f42a89b29d9b9))
* **deps:** bump the dependencies group with 2 updates ([029102b](https://github.com/Apollogeddon/ht-website/commit/029102ba34c5cf7259cbe4deee24b6915728685e))

## [1.1.1](https://github.com/Apollogeddon/ht-website/compare/v1.1.0...v1.1.1) (2026-01-28)


### Bug Fixes

* **testing:** exclude changelog from link checker ([2d298bd](https://github.com/Apollogeddon/ht-website/commit/2d298bdc48cff83642809987015e469ebd58895f))

## [1.1.0](https://github.com/Apollogeddon/ht-website/compare/v1.0.5...v1.1.0) (2026-01-28)


### Features

* **contact:** prepare contact form for dynamic submission ([762f821](https://github.com/Apollogeddon/ht-website/commit/762f821595d9eef66614e8f15691cb0bc5c6808f))


### Bug Fixes

* **seo:** add comprehensive SEO and social sharing metadata ([23497cb](https://github.com/Apollogeddon/ht-website/commit/23497cb7cbf0bfbdbd1a82eff290e5c3013555e8))

## [1.0.5](https://github.com/Apollogeddon/ht-website/compare/v1.0.4...v1.0.5) (2026-01-28)


### Bug Fixes

* **config:** align base URL path handling ([7e5ead8](https://github.com/Apollogeddon/ht-website/commit/7e5ead88c3019fd7a08cd992f2f1b92535d25053))

## [1.0.4](https://github.com/Apollogeddon/ht-website/compare/v1.0.3...v1.0.4) (2026-01-28)


### Bug Fixes

* **config:** configure custom site domain ([87f681c](https://github.com/Apollogeddon/ht-website/commit/87f681c8d9f696bee0a3e7a367cf0f6a9b7bc99d))

## [1.0.3](https://github.com/Apollogeddon/ht-website/compare/v1.0.2...v1.0.3) (2026-01-27)


### Bug Fixes

* **config:** ignore CHANGELOG.md in markdownlint ([3033cac](https://github.com/Apollogeddon/ht-website/commit/3033cacc7c88c8d6b59670c389d2d4d0c22e7018))

## [1.0.2](https://github.com/Apollogeddon/ht-website/compare/v1.0.1...v1.0.2) (2026-01-27)


### Bug Fixes

* **config:** correct base url typo ([0fbcbfc](https://github.com/Apollogeddon/ht-website/commit/0fbcbfcc1249eec3ad50ff1aed4c5faa608adb4f))

## [1.0.1](https://github.com/Apollogeddon/ht-website/compare/v1.0.0...v1.0.1) (2026-01-27)


### Bug Fixes

* **readme:** add centred logo to readme ([4a39e25](https://github.com/Apollogeddon/ht-website/commit/4a39e254cb97d49d9fdd060246798e5e4d8bb14b))

## 1.0.0 (2026-01-27)

### Features

* **assets:** utilise Astro Image component for logo ([949c381](https://github.com/Apollogeddon/ht-website/commit/949c381df293c2d1d07a99aca6f9b4513623ee50))
* **blog:** add blog listing and post pages ([b618c67](https://github.com/Apollogeddon/ht-website/commit/b618c6749792dec0395e7b857edb78ae088ff9e5))
* **content:** add initial content types and entries ([12718e9](https://github.com/Apollogeddon/ht-website/commit/12718e9c7823c2ef866dc294660e77af49c4d493))
* **core:** add application constants, styles and UI classes ([42755a4](https://github.com/Apollogeddon/ht-website/commit/42755a4292eddeacc13ccf1716d099541a63125b))
* **layout:** add main application layout ([971562e](https://github.com/Apollogeddon/ht-website/commit/971562ef25f64c552f7e3f54ac1ea27a5dcc14a2))
* **pages:** add about, contact, and policies pages ([50bd00a](https://github.com/Apollogeddon/ht-website/commit/50bd00abe8e5386605d8ce37d85f8d7b14c42c6d))
* **pages:** add home page ([1393297](https://github.com/Apollogeddon/ht-website/commit/13932979c709727faf532cf101da81a01a3c257b))
* **pages:** add solutions page ([2c32048](https://github.com/Apollogeddon/ht-website/commit/2c32048b0b4a5a488ee2592f2ef6ee8532684373))
* **setup:** initialise astro project with react and tailwind ([6b46a79](https://github.com/Apollogeddon/ht-website/commit/6b46a79b012c617de49a91aa68908d37b963d42f))
* **testimonials:** add testimonials page ([d8fc0ff](https://github.com/Apollogeddon/ht-website/commit/d8fc0ff9378c1ff412f56727989c2ffbbb05e933))
* **transitions:** implement view transitions and active nav link styling ([d6bc634](https://github.com/Apollogeddon/ht-website/commit/d6bc63453bb323481367d4b8b4447981ae36350a))
* **ui:** add header, footer and theme toggle ([eefd744](https://github.com/Apollogeddon/ht-website/commit/eefd744497305a86b0e48e32bb8a63906c2de4e8))
