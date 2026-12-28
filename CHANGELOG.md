# Changelog

## [1.1.0](https://github.com/ZephyrCloudIO/tap-miniapp-examples/compare/v1.0.5...v1.1.0) (2026-12-28)


### Features

* **calendar:** Connect to CRM, so cal.with-tap.ai bookings land in TAP CRM ([#173](https://github.com/ZephyrCloudIO/tap-miniapp-examples/issues/173)) ([c8b7c46](https://github.com/ZephyrCloudIO/tap-miniapp-examples/commit/c8b7c46d6893896838bb9c71dc35fe47472d735b))
* **calendar:** redesign Booking pages and Automations, speed up event loading ([#163](https://github.com/ZephyrCloudIO/tap-miniapp-examples/issues/163)) ([8d5c280](https://github.com/ZephyrCloudIO/tap-miniapp-examples/commit/8d5c28078e959d33d0ffefc13bc78f2eed14da5c))


### Bug fixes

* **calendar-gateway:** cache-first event reads, sync recovery, and queued rebuilds ([#161](https://github.com/ZephyrCloudIO/tap-miniapp-examples/issues/161)) ([c209944](https://github.com/ZephyrCloudIO/tap-miniapp-examples/commit/c209944289b7eac34e6efddabe32a5139c6b0efb))
* **calendar:** add "+N more" to all-day rows and month cells ([#162](https://github.com/ZephyrCloudIO/tap-miniapp-examples/issues/162)) ([9d45861](https://github.com/ZephyrCloudIO/tap-miniapp-examples/commit/9d45861da308686b150ef41ce5e7cd625abb4e0f))
* **calendar:** add missing hold event so the domain fixture validates ([#160](https://github.com/ZephyrCloudIO/tap-miniapp-examples/issues/160)) ([939af9c](https://github.com/ZephyrCloudIO/tap-miniapp-examples/commit/939af9cc3f153084ed012714787f26c458c352d1))
* **calendar:** lay out overlapping events side by side and drop duplicate RSVP icons ([#159](https://github.com/ZephyrCloudIO/tap-miniapp-examples/issues/159)) ([8d860c4](https://github.com/ZephyrCloudIO/tap-miniapp-examples/commit/8d860c4ce4360fede683ee5c8765d844989ec51b))
* **calendar:** remove the no-op three-dots button and test the account menu ([#168](https://github.com/ZephyrCloudIO/tap-miniapp-examples/issues/168)) ([db6822a](https://github.com/ZephyrCloudIO/tap-miniapp-examples/commit/db6822ab4ebbf95dc9c86bcb75d7ca30db12ec1f))
* **deps:** update dependency @modelcontextprotocol/server to v2.3.0 [security] ([#176](https://github.com/ZephyrCloudIO/tap-miniapp-examples/issues/176)) ([38f43af](https://github.com/ZephyrCloudIO/tap-miniapp-examples/commit/38f43af80ef3c668118275eca79abba443811794))
* **deps:** update dependency zod to v4.6.6 [security] ([#177](https://github.com/ZephyrCloudIO/tap-miniapp-examples/issues/177)) ([b241b1f](https://github.com/ZephyrCloudIO/tap-miniapp-examples/commit/b241b1fcf856ba2f71b3b5812b99a8fd5125a360))


### Maintenance

* **deps:** pin dependencies ([#184](https://github.com/ZephyrCloudIO/tap-miniapp-examples/issues/184)) ([85e7bc7](https://github.com/ZephyrCloudIO/tap-miniapp-examples/commit/85e7bc7f993dedeab5225a228f258d028c5a852b))
* **deps:** pin dependency puppeteer to 25.10.0 ([#185](https://github.com/ZephyrCloudIO/tap-miniapp-examples/issues/185)) ([2f4344c](https://github.com/ZephyrCloudIO/tap-miniapp-examples/commit/2f4344cf1968d98c75d655fb0db74851b2dc3b4c))
* **deps:** update dependency @rsbuild/plugin-react to v2.1.1 ([#186](https://github.com/ZephyrCloudIO/tap-miniapp-examples/issues/186)) ([ecb471b](https://github.com/ZephyrCloudIO/tap-miniapp-examples/commit/ecb471b41a85efd09c3c5177adac8f75c53e8297))
* **deps:** update dependency happy-dom to v21 [security] ([#178](https://github.com/ZephyrCloudIO/tap-miniapp-examples/issues/178)) ([bf6223f](https://github.com/ZephyrCloudIO/tap-miniapp-examples/commit/bf6223f3250c5d28d8a2ac61b3ed5b373923b4b1))
* **deps:** update dependency moment-timezone to v0.6.6 ([#187](https://github.com/ZephyrCloudIO/tap-miniapp-examples/issues/187)) ([cecb721](https://github.com/ZephyrCloudIO/tap-miniapp-examples/commit/cecb72167f9fe83d827a1d2f6be9a5eec5fcf8d2))
* **deps:** update dependency postal-mime to v4 [security] ([#180](https://github.com/ZephyrCloudIO/tap-miniapp-examples/issues/180)) ([6c91dfd](https://github.com/ZephyrCloudIO/tap-miniapp-examples/commit/6c91dfda9cc68e2e095e20f521e763bfe03ac7b8))
* **deps:** update dependency vitest to v4.1.11 [security] ([#175](https://github.com/ZephyrCloudIO/tap-miniapp-examples/issues/175)) ([596c20e](https://github.com/ZephyrCloudIO/tap-miniapp-examples/commit/596c20ebb351eaa6f360695876470efee350582f))
* **deps:** update dependency vitest to v4.1.12 ([#188](https://github.com/ZephyrCloudIO/tap-miniapp-examples/issues/188)) ([b061bdc](https://github.com/ZephyrCloudIO/tap-miniapp-examples/commit/b061bdc6899e799f4a6f391736a7bd534b26b974))
* **miniapp-index:** add optional miniappIndex metadata to apps ([#158](https://github.com/ZephyrCloudIO/tap-miniapp-examples/issues/158)) ([080e971](https://github.com/ZephyrCloudIO/tap-miniapp-examples/commit/080e97152d999dce498a41de1858717627b952fc))
* remove TAP Email Coordinator monitor workflow ([#164](https://github.com/ZephyrCloudIO/tap-miniapp-examples/issues/164)) ([512a31d](https://github.com/ZephyrCloudIO/tap-miniapp-examples/commit/512a31dd348778a91ca675c0860db64d299fc388))
* **zephyr:** update zephyr plugins to 1.5.0 ([#155](https://github.com/ZephyrCloudIO/tap-miniapp-examples/issues/155)) ([a1e7765](https://github.com/ZephyrCloudIO/tap-miniapp-examples/commit/a1e776549a665805f28a42f54edb64581f813dba))
