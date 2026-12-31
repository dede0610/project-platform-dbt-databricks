# Changelog

## [1.3.1](https://github.com/dede0610/project-platform-dbt-databricks/compare/v1.3.0...v1.3.1) (2026-12-31)


### ⚙️ Maintenance

* **deps:** bump dbt from 2.0.13 to 2.0.14 in the runtime-dependencies group ([#81](https://github.com/dede0610/project-platform-dbt-databricks/issues/81)) ([bbc5c69](https://github.com/dede0610/project-platform-dbt-databricks/commit/bbc5c69823d677b989e97ade0d09978b8912b71d))
* **deps:** bump dbt from 2.0.13 to 2.0.20 in the runtime-dependencies group ([#89](https://github.com/dede0610/project-platform-dbt-databricks/issues/89)) ([6ccc09c](https://github.com/dede0610/project-platform-dbt-databricks/commit/6ccc09c22124a27e16ff0818db72c6596da0f8a5))
* **deps:** roll back dbt to 2.0.13 ([#88](https://github.com/dede0610/project-platform-dbt-databricks/issues/88)) ([0f0b3bb](https://github.com/dede0610/project-platform-dbt-databricks/commit/0f0b3bb67d40e8d4e30db0324bed6dfc6ae1ffed))
* replace dbt version with dbt Fusion in README ([#95](https://github.com/dede0610/project-platform-dbt-databricks/issues/95)) ([207d5fa](https://github.com/dede0610/project-platform-dbt-databricks/commit/207d5faf56438b57552e835e710877bc135d4276))

## [1.3.0](https://github.com/dede0610/project-platform-dbt-databricks/compare/v1.2.3...v1.3.0) (2026-12-03)


### 🚀 New Features

* filter customer mart to names starting with k ([#77](https://github.com/dede0610/project-platform-dbt-databricks/issues/77)) ([ae82af3](https://github.com/dede0610/project-platform-dbt-databricks/commit/ae82af3719010a6f988ec3728bc7bda3abb7cb5d))

## [1.2.3](https://github.com/dede0610/project-platform-dbt-databricks/compare/v1.2.2...v1.2.3) (2026-11-30)


### 🐛 Bug Fixes

* publish generated dbt docs site ([#76](https://github.com/dede0610/project-platform-dbt-databricks/issues/76)) ([53c1f08](https://github.com/dede0610/project-platform-dbt-databricks/commit/53c1f0877af72ddbfbc3b4db880ace47aa86243e))


### 📚 Documentation

* update dbt version in README ([#74](https://github.com/dede0610/project-platform-dbt-databricks/issues/74)) ([8a44efe](https://github.com/dede0610/project-platform-dbt-databricks/commit/8a44efe7cc22796ed5463cc9bcc7f819bba1dfc3))

## [1.2.2](https://github.com/dede0610/project-platform-dbt-databricks/compare/v1.2.1...v1.2.2) (2026-11-30)


### ⚙️ Maintenance

* **databricks:** use dbt v2 in job environment ([#73](https://github.com/dede0610/project-platform-dbt-databricks/issues/73)) ([dc0e51e](https://github.com/dede0610/project-platform-dbt-databricks/commit/dc0e51e68341356394c94fb61276f9081513408d))
* **deps:** upgrade dbt from v1 to v2 ([#53](https://github.com/dede0610/project-platform-dbt-databricks/issues/53)) ([5343f31](https://github.com/dede0610/project-platform-dbt-databricks/commit/5343f3142de50f657b9d7ad97e30230c0a1e7df6))

## [1.2.1](https://github.com/dede0610/project-platform-dbt-databricks/compare/v1.2.0...v1.2.1) (2026-11-22)


### 🐛 Bug Fixes

* remove customer name filter ([#68](https://github.com/dede0610/project-platform-dbt-databricks/issues/68)) ([f758822](https://github.com/dede0610/project-platform-dbt-databricks/commit/f7588221c4324eed3906c8cfa63f50b5ce061f97))

## [1.2.0](https://github.com/dede0610/project-platform-dbt-databricks/compare/v1.1.0...v1.2.0) (2026-11-09)


### 🚀 New Features

* add sales insights to Streamlit dashboard ([#56](https://github.com/dede0610/project-platform-dbt-databricks/issues/56)) ([5051b82](https://github.com/dede0610/project-platform-dbt-databricks/commit/5051b827349ae6dd8fd52e5b54cd3a2c9e07da34))
* remove customer subset caption ([#59](https://github.com/dede0610/project-platform-dbt-databricks/issues/59)) ([9ffc766](https://github.com/dede0610/project-platform-dbt-databricks/commit/9ffc7662030f023a7386cddaa9be269303a43662))
* remove sales trend chart ([#58](https://github.com/dede0610/project-platform-dbt-databricks/issues/58)) ([b828b1e](https://github.com/dede0610/project-platform-dbt-databricks/commit/b828b1eb76b7a2f145afc8c54cf539ddafdedd20))


### 🐛 Bug Fixes

* use available order item category fields ([#57](https://github.com/dede0610/project-platform-dbt-databricks/issues/57)) ([8d604c2](https://github.com/dede0610/project-platform-dbt-databricks/commit/8d604c29285ef14d68f950b7b3dae9c60b328a4d))


### ⚙️ Maintenance

* exclude src/macros/ from sqlfluff-lint checks ([64b04c8](https://github.com/dede0610/project-platform-dbt-databricks/commit/64b04c8f9ddf95ffdd5da14b887ac6f086307ab7))
* ignore Streamlit test artifacts ([#62](https://github.com/dede0610/project-platform-dbt-databricks/issues/62)) ([999eaed](https://github.com/dede0610/project-platform-dbt-databricks/commit/999eaeda461422490009cef4aa4afbc40f8a5062))
* reorganize justfile recipes ([26bba44](https://github.com/dede0610/project-platform-dbt-databricks/commit/26bba445d6a9493d395f0b6d69e774fbeb5dd904))
* simplify date casting in staging SQL models ([c698039](https://github.com/dede0610/project-platform-dbt-databricks/commit/c6980392dd8c4d85dd4ce34806fa99b3c2499042))
* update SQLFluff configuration for dbt templater and project directory ([79c275e](https://github.com/dede0610/project-platform-dbt-databricks/commit/79c275e78c304419520716b407ef96dcbfa1fabe))
* update sqlfluff version and dependencies in pre-commit config ([24e08e5](https://github.com/dede0610/project-platform-dbt-databricks/commit/24e08e5f5d7dd9341f900301653620c34ed184df))


### 📚 Documentation

* add repository Copilot instructions ([#51](https://github.com/dede0610/project-platform-dbt-databricks/issues/51)) ([87614d5](https://github.com/dede0610/project-platform-dbt-databricks/commit/87614d563296cfa72608da82cb9f9ae31a5d63fe))
* document dedicated dbt ci service principal ([#64](https://github.com/dede0610/project-platform-dbt-databricks/issues/64)) ([0a1fe04](https://github.com/dede0610/project-platform-dbt-databricks/commit/0a1fe04c6e08ee2cb3142fbb31d05214ae849069))
* list Streamlit app tests in repository structure ([#67](https://github.com/dede0610/project-platform-dbt-databricks/issues/67)) ([e73161d](https://github.com/dede0610/project-platform-dbt-databricks/commit/e73161d7e37a1ad7e58e9fb05c75f717ef463a82))
* show repository structure as a tree ([cf30382](https://github.com/dede0610/project-platform-dbt-databricks/commit/cf30382b7d4b9303ecbcba3fd51464600cb95cb9))
* simplify pull request template ([#52](https://github.com/dede0610/project-platform-dbt-databricks/issues/52)) ([aca90c3](https://github.com/dede0610/project-platform-dbt-databricks/commit/aca90c341a523f0cfcc551db8861ba3b9a3cd8e6))

## [1.1.0](https://github.com/dede0610/project-platform-dbt-databricks/compare/v1.0.0...v1.1.0) (2026-10-27)


### 🚀 New Features

* add Addy Osmani code review skill ([#49](https://github.com/dede0610/project-platform-dbt-databricks/issues/49)) ([2f77c54](https://github.com/dede0610/project-platform-dbt-databricks/commit/2f77c54ec9305989ee9168ef585a353e78c03d27))


### 📚 Documentation

* add AI code review guidance ([#47](https://github.com/dede0610/project-platform-dbt-databricks/issues/47)) ([be552ee](https://github.com/dede0610/project-platform-dbt-databricks/commit/be552eee7c274796521bafe1db9d50df906203e6))

## [1.0.0](https://github.com/dede0610/project-platform-dbt-databricks/compare/v0.6.1...v1.0.0) (2026-10-27)


### ⚠ BREAKING CHANGES

* declare v1.0.0 release baseline ([#45](https://github.com/dede0610/project-platform-dbt-databricks/issues/45))

### ⚙️ Maintenance

* declare v1.0.0 release baseline ([#45](https://github.com/dede0610/project-platform-dbt-databricks/issues/45)) ([f7510b5](https://github.com/dede0610/project-platform-dbt-databricks/commit/f7510b5c6212c5bdc169345455ce9e4d7bc47441))

## [0.6.1](https://github.com/dede0610/project-platform-dbt-databricks/compare/v0.6.0...v0.6.1) (2026-10-23)


### 🐛 Bug Fixes

* **docs:** correct typos and enhance README clarity; add repository structure and deployment lifecycle sections ([5a59a9e](https://github.com/dede0610/project-platform-dbt-databricks/commit/5a59a9e4abc3322ed5afda379ac735cfc5063e2d))
* reorder Streamlit app deployment steps in workflow ([5423c80](https://github.com/dede0610/project-platform-dbt-databricks/commit/5423c800a79466275289e181266defc3466b068d))


### 📚 Documentation

* add link to published dbt documentation in README ([19c73e5](https://github.com/dede0610/project-platform-dbt-databricks/commit/19c73e5bf5f299043ccdb49cd59de35c60627a55))

## [0.6.0](https://github.com/dede0610/project-platform-dbt-databricks/compare/v0.5.0...v0.6.0) (2026-10-23)


### 🚀 New Features

* **customers:** filter results to include only customers with names starting with 'K' ([aef40ec](https://github.com/dede0610/project-platform-dbt-databricks/commit/aef40ecb9875a7d1fb31f6f3590c21ed001a67b9))
* **devcontainer:** add pre-commit hooks installation ([c96ee71](https://github.com/dede0610/project-platform-dbt-databricks/commit/c96ee710e7ae0bbe74417094def76efee608e7bd))
* **docs:** publish dbt docs to GitHub Pages ([#34](https://github.com/dede0610/project-platform-dbt-databricks/issues/34)) ([2fb0914](https://github.com/dede0610/project-platform-dbt-databricks/commit/2fb09141db7dd1e9cb30ea2454dbaef1ab47b850))
* **pre-commit:** add merge conflict checker to pre-commit hooks ([cd4105f](https://github.com/dede0610/project-platform-dbt-databricks/commit/cd4105fdc94d806489a02e6e9524973b184f0a93))
* publish dbt docs from production release ([#37](https://github.com/dede0610/project-platform-dbt-databricks/issues/37)) ([532a00f](https://github.com/dede0610/project-platform-dbt-databricks/commit/532a00fed2d02f7033492067fd54766dcbe95386))


### 🐛 Bug Fixes

* **docs:** use OAuth secrets for dbt docs ([#38](https://github.com/dede0610/project-platform-dbt-databricks/issues/38)) ([b2b25d9](https://github.com/dede0610/project-platform-dbt-databricks/commit/b2b25d983e5c140a2b90fd54029cbbcc9afb3966))
* **streamlit:** handle result metadata for type checking ([#36](https://github.com/dede0610/project-platform-dbt-databricks/issues/36)) ([3ad7c50](https://github.com/dede0610/project-platform-dbt-databricks/commit/3ad7c50e1a6d25f0bfbb45720300198f7d5cebb2))


### ⚙️ Maintenance

* **github-actions:** remove setup-git-for-dbt-deps action ([8e12dd4](https://github.com/dede0610/project-platform-dbt-databricks/commit/8e12dd45453b484af2f8eb6c8a9eae029637e0c6))
* **streamlit:** use uv instead of pip ([fdc415c](https://github.com/dede0610/project-platform-dbt-databricks/commit/fdc415c55e57daf8c5aadc4c0ee79638396cd141))


### 📚 Documentation

* **README:** enhance project description and add details about Streamlit app deployment ([1725be6](https://github.com/dede0610/project-platform-dbt-databricks/commit/1725be6ba21139d5b99d0639207d6e4dca36d618))
* **README:** update project description and clarify deployment requirements ([5cb9000](https://github.com/dede0610/project-platform-dbt-databricks/commit/5cb9000856943b97f817f1ec016e338d67ee504f))

## [0.5.0](https://github.com/dede0610/project-platform-dbt-databricks/compare/v0.4.0...v0.5.0) (2026-10-22)


### 🚀 New Features

* **deploy:** specify source code path for Streamlit app deployment ([9f4d6e3](https://github.com/dede0610/project-platform-dbt-databricks/commit/9f4d6e3175d34f07f26ff4f75224264c453870b3))

## [0.4.0](https://github.com/dede0610/project-platform-dbt-databricks/compare/v0.3.1...v0.4.0) (2026-10-22)


### 🚀 New Features

* **deploy:** add Streamlit app deployment step to reusable workflow ([c01bda2](https://github.com/dede0610/project-platform-dbt-databricks/commit/c01bda2071ebfa777929c021f13b45dd63f92b72))
* **streamlit:** add curated customer KPI app ([#30](https://github.com/dede0610/project-platform-dbt-databricks/issues/30)) ([d75a98a](https://github.com/dede0610/project-platform-dbt-databricks/commit/d75a98a774e45f921094489855627b5b001b0ea3))
* **validate:** add bundle validation step for Databricks in PR workflow ([66ac663](https://github.com/dede0610/project-platform-dbt-databricks/commit/66ac663cd6465efc726d71b9f7cacc727393e37d))


### ⚙️ Maintenance

* **gitignore:** add .vscode directory to .gitignore ([f1ab2f8](https://github.com/dede0610/project-platform-dbt-databricks/commit/f1ab2f8e4be3c74c08c04d23bb683787a71ee597))
* **vscode:** remove settings.json file ([6ac47a8](https://github.com/dede0610/project-platform-dbt-databricks/commit/6ac47a886eed6a0ca5f10bb80fe2b1ad544cfce0))

## [0.3.1](https://github.com/dede0610/project-platform-dbt-databricks/compare/v0.3.0...v0.3.1) (2026-10-21)


### ⚙️ Maintenance

* **bundle:** externalise service principal ID ([a5e3dd3](https://github.com/dede0610/project-platform-dbt-databricks/commit/a5e3dd3bca7d16da355be8b792d620f024c28420))
* **databricks:** rename service principal ID variables for clarity and update permissions ([2009b41](https://github.com/dede0610/project-platform-dbt-databricks/commit/2009b419692a97488d1ae0d6baaee6fcc35a8fbe))
* **deploy:** update service principal ID to use correct secret ([0cea21f](https://github.com/dede0610/project-platform-dbt-databricks/commit/0cea21f54482fe1389bb76b60fd412a49821b60d))
* **devcontainer:** configure Databricks devcontainer ([12b0ab7](https://github.com/dede0610/project-platform-dbt-databricks/commit/12b0ab711b2a6b72c1ff308932f7e4bb53bf8f2d))


### 📚 Documentation

* refresh project README ([aed53d8](https://github.com/dede0610/project-platform-dbt-databricks/commit/aed53d830240efa606cc411900c88ba31cf847a1))

## [0.3.0](https://github.com/dede0610/project-platform-dbt-databricks/compare/v0.2.0...v0.3.0) (2026-10-20)


### 🚀 New Features

* **bundle:** add environment tags and local schedule ([f0e7acd](https://github.com/dede0610/project-platform-dbt-databricks/commit/f0e7acdb3af0f37887032a2c4f97a61d6b3fe2cc))
* configure target service principal permissions ([#27](https://github.com/dede0610/project-platform-dbt-databricks/issues/27)) ([739436a](https://github.com/dede0610/project-platform-dbt-databricks/commit/739436a33eceb58bd3429d6a0a1e817b29cd3f8c))


### 🐛 Bug Fixes

* **bundle:** set Databricks job run identity ([c60979f](https://github.com/dede0610/project-platform-dbt-databricks/commit/c60979f126b688cfadac87fe3c5a71000f1bd9b1))
* include seeds in dbt build selection ([babd0e0](https://github.com/dede0610/project-platform-dbt-databricks/commit/babd0e0e56ff8376b5739ba3be111385b52cb038))
* select Databricks OAuth M2M authentication ([cf57f51](https://github.com/dede0610/project-platform-dbt-databricks/commit/cf57f51beef78d8615c86d3c1858052311d37366))
* use service principal IDs for job permissions ([7d904d0](https://github.com/dede0610/project-platform-dbt-databricks/commit/7d904d0a506ec3e8bfd013cd576730f5e468f5e4))

## [0.2.0](https://github.com/dede0610/vg-data-hub-dbt-databricks/compare/v0.1.1...v0.2.0) (2026-10-20)


### 🚀 New Features

* seed dbt data before build ([#23](https://github.com/dede0610/vg-data-hub-dbt-databricks/issues/23)) ([60985f2](https://github.com/dede0610/vg-data-hub-dbt-databricks/commit/60985f2e62b003665b234029e33b66d040616217))

## [0.1.1](https://github.com/dede0610/vg-data-hub-dbt-databricks/compare/v0.1.0...v0.1.1) (2026-10-20)


### ⚙️ Maintenance

* update target catalogs ([#21](https://github.com/dede0610/vg-data-hub-dbt-databricks/issues/21)) ([aa6c2ed](https://github.com/dede0610/vg-data-hub-dbt-databricks/commit/aa6c2ed5e00340df98807d9605c4c53697c1d75c))

## [0.1.0](https://github.com/dede0610/vg-data-hub-dbt-databricks/compare/v0.0.1...v0.1.0) (2026-10-20)


### 🚀 New Features

* add staging and marts models ([ed51941](https://github.com/dede0610/vg-data-hub-dbt-databricks/commit/ed5194148af57f7dab84657c392cfbe6b5cc6956))
* initial commit ([b51ed8e](https://github.com/dede0610/vg-data-hub-dbt-databricks/commit/b51ed8e6afcaa72558912aa2c0c6ba61320adfe4))
* initial set-up ([#1](https://github.com/dede0610/vg-data-hub-dbt-databricks/issues/1)) ([e4435a6](https://github.com/dede0610/vg-data-hub-dbt-databricks/commit/e4435a652fb86f6127ca2e7d0e27fd3a56063e95))
* remove budget_policy from DAB ([689b866](https://github.com/dede0610/vg-data-hub-dbt-databricks/commit/689b8669b0c381fdaadf478d8b68ea6958bc60b5))


### 🐛 Bug Fixes

* reference source in location unit test ([d73e50b](https://github.com/dede0610/vg-data-hub-dbt-databricks/commit/d73e50be014cdd91f1a85a5f4b0f3d284af970d0))
* remove ci_cd/.user.yml ([#18](https://github.com/dede0610/vg-data-hub-dbt-databricks/issues/18)) ([9e0d028](https://github.com/dede0610/vg-data-hub-dbt-databricks/commit/9e0d0287eeb770fac5d101551009d63cb0fb38df))
* resolve local dbt dependency setup ([064c85d](https://github.com/dede0610/vg-data-hub-dbt-databricks/commit/064c85dae73aba8850d11708575d82d7abf54911))


### ⚙️ Maintenance

* apply project dbt formatting ([dfcf7ef](https://github.com/dede0610/vg-data-hub-dbt-databricks/commit/dfcf7ef03e8313611fc84e280aa2848c8d06dbba))
* configure raw seed schema ([25dcf44](https://github.com/dede0610/vg-data-hub-dbt-databricks/commit/25dcf44fa6c9ccff900d72705433cc4d8a21d5dc))
* **dbt:** move project configuration under src ([5015b0f](https://github.com/dede0610/vg-data-hub-dbt-databricks/commit/5015b0f104d5846a5d15e36c522cbb503ce4ad60))
* **dbt:** pin core and adapter dependencies ([d01e0ff](https://github.com/dede0610/vg-data-hub-dbt-databricks/commit/d01e0ffc40f27ceaa78d2ebbdd9409e0b036f440))
* **dbt:** upgrade adapter and update bundle config ([9e60c13](https://github.com/dede0610/vg-data-hub-dbt-databricks/commit/9e60c136f1cb53572c7fd8f4996495a8cf8de2bc))
* **deps:** bump dbt-databricks in the runtime-dependencies group ([#2](https://github.com/dede0610/vg-data-hub-dbt-databricks/issues/2)) ([abfbe3a](https://github.com/dede0610/vg-data-hub-dbt-databricks/commit/abfbe3a22e1e720efbafe43fe5bf7635b6784c8a))
* ignore local environment file ([335adb3](https://github.com/dede0610/vg-data-hub-dbt-databricks/commit/335adb31f51d4c29fd7c62ac7e6f651e4d0c1550))
* **just:** remove activate recipe ([0633aa3](https://github.com/dede0610/vg-data-hub-dbt-databricks/commit/0633aa3667dd7509c3a1bdf2ac753c1a49fda149))
* remove bundle helper recipes ([2ce5bf6](https://github.com/dede0610/vg-data-hub-dbt-databricks/commit/2ce5bf69cf722a6ec86d2c7f5d57b7d679988a05))
* stop ignoring root env file ([a6860bd](https://github.com/dede0610/vg-data-hub-dbt-databricks/commit/a6860bd431463bb592ccaa07253a969114bb2616))
* update local bundle configuration ([8bcbd16](https://github.com/dede0610/vg-data-hub-dbt-databricks/commit/8bcbd16ddbe868c3735f55b8af377260fa11c0cc))
* update project ownership and test profile ([973aa37](https://github.com/dede0610/vg-data-hub-dbt-databricks/commit/973aa37f93eecaab25107673cc79c05158db5ac6))
* use bash for just recipes ([680c415](https://github.com/dede0610/vg-data-hub-dbt-databricks/commit/680c415ea6ab2442cc1310a32ba4c9de7bb200c2))
