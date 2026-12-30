# CHANGELOG

## [v1.4.0](https://github.com/NubeIO/rubix-ce/tree/v1.4.0) (2026-12-30)

- Fix: slow sidebar and navigation with large supervisors (#2121)
- Add host meta tags (#2123)
- Add bulk tags/meta tags for hosts and save both with one button (#2125)
- Fix: disable macOS autocorrect and autocapitalize in inputs (#2126)
- macOS Silicon release: set app version, ship as an app bundle, fix app shown as damaged (#2128, #2130, #2132)
- Write app logs to ~/rubix/logs with rotation (#2129)
- Fix: create OpenVPN client.conf if it doesn't exist (#2134)
- Hosts status: refresh checks status live, with a spinner (#2135)
- Bulk installs: no leftover module versions, rolling concurrency, faster ping (#2137)
- Sidebar search, and a faster first load (#2138)
- Configure OpenVPN in LAN through Rubix OS, with OpenVPN only tokens (#2140)
- Fix points pallet bulk add ignoring per-point Write switch (#2144)
- Point history: fit chart axis to data, one-click range picker (#2145)
- Sort, filter and bulk download/delete device backups (#2146)
- Add Install Rubix OS step to host wizard (#2147)
- Support binary BACnet mapping and link type choice in Link Builder (#2148)
- Create and manage scoped API tokens, with Write schedule action (#2149, #2153)
- Sidebar icons for locations, groups, hosts, networks and sections (#2150)
- Consistent search inputs: icon, clear, clear placeholders (#2151)
- Add an audit log page for supervisors and hosts (#2154)
- Fix: reload host pages when switching to the same menu of another host (#2157)
- Fix: keep table selections when searching (#2158)
- Fix: supervisor install failing at backup when the SQLite journal disappears (#2160)
- Prerequisites:
  - rubix-os >= v1.4.0

## [v1.4.0-rc.9](https://github.com/NubeIO/rubix-ce/tree/v1.4.0-rc.9) (2026-12-02)

- Add Write schedule action to scoped tokens (#2153)
- Add an audit log page for supervisors and hosts (#2154)
- Prerequisites:
  - rubix-os >= v1.4.0-rc.8

## [v1.4.0-rc.8](https://github.com/NubeIO/rubix-ce/tree/v1.4.0-rc.8) (2026-11-26)

- Fix points pallet bulk add ignoring per-point Write switch (#2144)
- Point history: fit chart axis to data, one-click range picker (#2145)
- Sidebar icons for locations, groups, hosts, networks and sections (#2150)
- Consistent search inputs: icon, clear, clear placeholders (#2151)
- Sort, filter and bulk download/delete device backups (#2146)
- Add Install Rubix OS step to host wizard (#2147)
- Support binary BACnet mapping and link type choice in Link Builder (#2148)
- Create and manage scoped API tokens (#2149)
- Prerequisites:
  - rubix-os >= v1.4.0-rc.7

## [v1.4.0-rc.7](https://github.com/NubeIO/rubix-ce/tree/v1.4.0-rc.7) (2026-11-23)

- Configure OpenVPN in LAN through Rubix OS, with OpenVPN only tokens (#2140)
- Prerequisites:
  - rubix-os >= v1.4.0-rc.6

## [v1.4.0-rc.6](https://github.com/NubeIO/rubix-ce/tree/v1.4.0-rc.6) (2026-11-13)

- Bulk installs: no leftover module versions, rolling concurrency, faster ping (#2137)
- Sidebar search, and a faster first load (#2138)

## [v1.4.0-rc.5](https://github.com/NubeIO/rubix-ce/tree/v1.4.0-rc.5) (2026-11-10)

- Fix: create OpenVPN client.conf if it doesn't exist (#2134)
- Hosts status: refresh checks status live, with a spinner (#2135)

## [v1.4.0-rc.4](https://github.com/NubeIO/rubix-ce/tree/v1.4.0-rc.4) (2026-11-09)

- Set app version in macOS Silicon release build (#2128)
- Fix: ship macOS Silicon release as an app bundle (#2130)
- Write app logs to ~/rubix/logs with rotation (#2129)
- Fix: macOS release app shown as damaged (#2132)

## [v1.4.0-rc.3](https://github.com/NubeIO/rubix-ce/tree/v1.4.0-rc.3) (2026-11-09)

- Add bulk tags/meta tags for hosts and save both with one button (#2125)
- Fix: disable macOS autocorrect and autocapitalize in inputs (#2126)

## [v1.4.0-rc.2](https://github.com/NubeIO/rubix-ce/tree/v1.4.0-rc.2) (2026-11-08)

- Add host meta tags (#2123)

## [v1.4.0-rc.1](https://github.com/NubeIO/rubix-ce/tree/v1.4.0-rc.1) (2026-10-19)

- Fix: slow sidebar and navigation with large supervisors (#2121)

## [v1.3.7](https://github.com/NubeIO/rubix-ce/tree/v1.3.7) (2026-09-25)

- A public release of 1.3.7
- Upgrade nubeio-rubix-lib-models-go to v1.15.11 (#2119)

## [v1.3.7-rc.2](https://github.com/NubeIO/rubix-ce/tree/v1.3.7-rc.2) (2026-09-07)

- Enable UART device ping in LoRa device context menu (#2117)

## [v1.3.7-rc.1](https://github.com/NubeIO/rubix-ce/tree/v1.3.7-rc.1) (2026-07-28)

- Speed Test page in CE (Settings → Speed Test) (#2113)
- Prerequisite:
   - Speed Test page requires **rubix-os >= v1.3.1-rc.1**
   - Other features work with earlier Rubix OS versions

## [v1.3.6](https://github.com/NubeIO/rubix-ce/tree/v1.3.6) (2026-06-09)

- Improvement/email paginations (#2111)
- Fix: wires dynamic inputs (#2110)

## [v1.3.5](https://github.com/NubeIO/rubix-ce/tree/v1.3.5) (2026-04-24)

- Fix: JSON marshalling for Wires nodes

## [v1.3.4](https://github.com/NubeIO/rubix-ce/tree/v1.3.4) (2026-03-17)

- Update Modbus Polling Stats

## [v1.3.3](https://github.com/NubeIO/rubix-ce/tree/v1.3.3) (2026-03-12)

- Support on ignore faulty data (#2105)

## [v1.3.2](https://github.com/NubeIO/rubix-ce/tree/v1.3.2) (2025-12-08)

- Fix: OpenVPN tool (#2101)

## [v1.3.1](https://github.com/NubeIO/rubix-ce/tree/v1.3.1) (2025-10-10)

- Sort navbar hosts alphabetically (#2099)

## [v1.3.0](https://github.com/NubeIO/rubix-ce/tree/v1.3.0) (2025-09-17)

- Add timezone in history graph (#2092)
- Add openvpn configuration for edgedevice (#2093)
- Improvement on App Description for LoRaModbusBrideApp (#2096)

## [v1.2.4](https://github.com/NubeIO/rubix-ce/tree/v1.2.4) (2025-05-13)

- Enable bulk update for enable concurrency and concurrency limit (#2086)

## [v1.2.3](https://github.com/NubeIO/rubix-ce/tree/v1.2.3) (2025-04-16)

- Fix schedules exception commit deletion (#2083)

## [v1.2.3.rc.2](https://github.com/NubeIO/rubix-ce/tree/v1.2.3-rc.2) (2025-04-10)

- Remove GitHub token configuration in welcome page (#2080)
- Show boolean values in table (#2081)

## [v1.2.3.rc.1](https://github.com/NubeIO/rubix-ce/tree/v1.2.3-rc.1) (2025-03-17)

- Add missing falsy check in alert conditions column

## [v1.2.2](https://github.com/NubeIO/rubix-ce/tree/v1.2.2) (2025-02-24)

- Fix: delete wires connections (#2074)
- Remove starts with pnt filter for pointsUUIDs (#2076)

## [v1.2.1](https://github.com/NubeIO/rubix-ce/tree/v1.2.1) (2025-02-03)

- Set existing alert tags while updating alert condition (#2067)
- Remove unused set to LocalStorage to fix edit rule (#2068)

## [v1.2.0](https://github.com/NubeIO/rubix-ce/tree/v1.2.0) (2025-01-16)

- A public release of 1.2.0
- Show point name in histories line graph tooltip (#2065)

## [v1.2.0-rc.4](https://github.com/NubeIO/rubix-ce/tree/v1.2.0-rc.4) (2025-01-09)

- Render html in overflow table cell (#2063)

## [v1.2.0-rc.3](https://github.com/NubeIO/rubix-ce/tree/v1.2.0-rc.3) (2024-12-18)

- Add flow point write bacnet node schema (#2050)

## [v1.2.0-rc.2](https://github.com/NubeIO/rubix-ce/tree/v1.2.0-rc.2) (2024-11-27)

- Hide alert ack timeout for status other than acknowledged (#2042)
- Add ability to bulk update status with acknowledge timeout (#2046)

## [v1.2.0-rc.1](https://github.com/NubeIO/rubix-ce/tree/v1.2.0-rc.1) (2024-10-31)

- Added alert acknowledge timeout (#2040)

## [v1.1.9](https://github.com/NubeIO/rubix-ce/tree/v1.1.9) (2025-01-06)

- Feature: GitHub token by GCP Secret Manager (#2057)
- Feature: Encrypt GitHub token (#2060)
- Fix different styling on group with extra bracket (#2056)

## [v1.1.8](https://github.com/NubeIO/rubix-ce/tree/v1.1.8) (2024-12-23)

- Updated bulk editor tag API (#2047)
- Fix nodes are not being deleted properly (#2049)
- Upgrade wails & Go version (#2053)

## [v1.1.7](https://github.com/NubeIO/rubix-ce/tree/v1.1.7) (2024-10-20)

- Fix: issue in sidebar refresh (#2035)

## [v1.1.6](https://github.com/NubeIO/rubix-ce/tree/v1.1.6) (2024-10-17)

- Remove transactions fetch in the alerts fetch (#2032)

## [v1.1.5](https://github.com/NubeIO/rubix-ce/tree/v1.1.5) (2024-10-04)

- Temp fix for Silicon macOS app

## [v1.1.4](https://github.com/NubeIO/rubix-ce/tree/v1.1.4) (2024-09-26)

- Refresh menu group on sidebar refresh; offline devices weren't turning into green (#2027)

## [v1.1.3](https://github.com/NubeIO/rubix-ce/tree/v1.1.3) (2024-08-30)

- Show config property name default_key as encrypted (#2012)
- Fix error on welcome screen (#2015)
- Fix: Button and states are disabled in the supervisor creation process (#2017)

## [v1.1.2](https://github.com/NubeIO/rubix-ce/tree/v1.1.2) (2024-08-16)

- Make the scrollbar more visible in virtual tables (#2004)

## [v1.1.2-rc.1](https://github.com/NubeIO/rubix-ce/tree/v1.1.2-rc.1) (2024-08-13)

- Update package-lock.json (#1996)
- Update package-lock.json for reactflow fix (#2000)
- Fix: FIFO /tmp/dlt cannot be open (#2002)
- Fix select column misalign in table (#1998)
- Add error boundary to our app (#2001)
- Select and load supervisor on create new supervisor (#2006)
- Show config value as --encrypted-- if its property is secret (#2007)
- Fix download doesn't work in RCE built from CI (#2008)

## [v1.1.1](https://github.com/NubeIO/rubix-ce/tree/v1.1.1) (2024-07-31)

- Select a default supervisor when the current selected supervisor has been disabled (#1982)
- Fix: running services application started value (#1986)
- Remove mosquitto persistence file (#1983)
- await node value fetch before setting refresh timeout (#1980)
- Fix: path name values after doing create/delete mapping on wires (#1992)
- Fix: issue with sidebar view items' context menu links (#1994)

## [v1.1.0](https://github.com/NubeIO/rubix-ce/tree/v1.1.0) (2024-07-18)

- Add reboot device in host page context menu (#1973)

## [v1.1.0-rc.3](https://github.com/NubeIO/rubix-ce/tree/v1.1.0-rc.3) (2024-07-16)

- Feature add a reboot option to the hosts page (#1968)
- Add Disconnected Since column in host table (#1967)

## [v1.1.0-rc.3](https://github.com/NubeIO/rubix-ce/tree/v1.1.0-rc.3) (2024-07-14)

- [Feature] Restart services job (#1963)
- Make templates work without valid token (#1965)
- Add an option for restart on config change (#1948)
- Bulk install/uninstall modules (#1960)

## [v1.1.0-rc.2](https://github.com/NubeIO/rubix-ce/tree/v1.1.0-rc.2) (2024-07-12)

- Update/Improve breadcrumb trail (#1922)
- Improvement on network device points navigation sidebar (#1940)
- Make host selections available in bulk actions modals (#1943)
- When adding a new node insert it at the end of the node list (#1953)
- Fix issue with parent child node link not appearing on importing (#1954)
- Merge pull request #1956 from NubeIO/1883-hide-logs
- [BugFix] Fix full content-menu not appearing (#1957)
- Add default fallback release (#1962)

## [v1.1.0-rc.1](https://github.com/NubeIO/rubix-ce/tree/v1.1.0-rc.1) (2024-06-25)

- Core metrics v1 (#1776)
- Alert conditions v1 (#1767)
- Add modbus commissioning tool (#1810)
- Improvement: Issue templates (#1911)

## [v1.0.2](https://github.com/NubeIO/rubix-ce/tree/v1.0.2) (2024-07-05)

- Fix: point creation issue (#1947)
- Fix: Null pointer exception on Restart ROS from submenu (#1949)

## [v1.0.1](https://github.com/NubeIO/rubix-ce/tree/v1.0.1) (2024-07-01)

- A public release to include all v1.0.1 release candidates

## [v1.0.1-rc.6](https://github.com/NubeIO/rubix-ce/tree/v1.0.1-rc.6) (2024-06-25)

- Fix bad performance on supervisor menu items with large number of host devices (#1930)
- Persist points history options state (#1921)
- Fix point discovery table being overflow & being cut of on small window width (#1926)
- Merge pull request #1929 from NubeIO/1927-bug-issue-switching-supervisors-from-table
- fix issue with encoded uri with spaces in connection name
- set selected supervisor key based un current connection UUID and name, and select that superviosr in the sidebar

## [v1.0.1-rc.5](https://github.com/NubeIO/rubix-ce/tree/v1.0.1-rc.5) (2024-06-20)

- sanitize bulk add points (#1925)
- fix auto-refresh resetting the point history graph plot (#1920)
- Fix create new location button in tools menu (#1919)
- Update/upgrade/replace npm packages that were having issues (#1912)

## [v1.0.1-rc.4](https://github.com/NubeIO/rubix-ce/tree/v1.0.1-rc.4) (2024-06-14)

- show warning for excluded characters in point name when creating a point, sanitize point name before sending to
  backend (#1915)
- Import/duplicate/template etc need to clear certain columns before creating flow items (#1910)

## [v1.0.1-rc.3](https://github.com/NubeIO/rubix-ce/tree/v1.0.1-rc.3) (2024-06-06)

- Remove filter causing system points to not show on service history (#1906)
- Remove a effect to check if the device is pingable or not (#1907)
- Auto refresh network and device (#1908)

## [v1.0.1-rc.2](https://github.com/NubeIO/rubix-ce/tree/v1.0.1-rc.2) (2024-06-04)

- Update unit init display to show select (#1903)
- Fix auto refresh issues (#1898)

## [v1.0.1-rc.1](https://github.com/NubeIO/rubix-ce/tree/v1.0.1-rc.1) (2024-06-03)

- Fix on create network, too many APIs being called (#1885)
- Timestamps improvements in the state column for network/dev/point (#1892)
- Update time format for status time in tooltip (#1897)
- Fix can't select same module if we move back to first step when adding a network (#1899)
- Added override to points unit field (#1895)

## [v1.0.0](https://github.com/NubeIO/rubix-ce/tree/v1.0.0) (2024-05-28)

- fixed point create form init issue (#1879)
- Update/limit history fetch size v1 (#1877)
- fixed dynamic output pin issue (#1881)
- Fix the issue with using new json schema (#1874)
- Show yellowish background for table items of networks/devices/points if disabled/fault (#1880)
- updated bacnet points table (#1875)
- updated bacnet point discovery table styles (#1865)
- fixed entity import mismatch warning messaging (#1870)
- Changes to identify and implement json-schema-form type object (#1869)
- fix deleting all hosts is not clearing up the host list (#1859)

## [v1.0.0-rc.9](https://github.com/NubeIO/rubix-ce/tree/v1.0.0-rc.9) (2024-05-16)

- Fix + create new location sometimes not showing up (#1854)
- Fix host creation from sidebar doesn't configure well (#1849)
- Small change for showing invalid datetime
- Add State, UpdatedAt fields & additional sorters in tables (#1844)
- Sort by rubix os version in host page (#1851)
- Remove unnecessary css styling causing issue with dashed variant antd button (#1850)
- Set boolean default and undefined output value to null (#1843)
- Increase version selector width and sort the versions (#1842)
- Fix: null pointer exception (#1827)
- Update/modbus baud rate override v1 (#1812)
- Added module enable after module installation (#1822)

## [v1.0.0-rc.8](https://github.com/NubeIO/rubix-ce/tree/v1.0.0-rc.8) (2024-04-24)

- Display version in RCE (#1821)

## [v1.0.0-rc.7](https://github.com/NubeIO/rubix-ce/tree/v1.0.0-rc.7) (2024-04-23)

- Bulk actions improvements & features (#1813)

## [v1.0.0-rc.6](https://github.com/NubeIO/rubix-ce/tree/v1.0.0-rc.6) (2024-04-18)

- Fix: cleanup plugins in download directory (#1818)

## [v1.0.0-rc.5](https://github.com/NubeIO/rubix-ce/tree/v1.0.0-rc.5) (2024-04-17)

- Add additional modules fields (#1795)
- Improvements/libraries (#1798)
- Bug/template restart check fix v2 (#1799)
- Updated lora icons (#1802)
- Updated alerts table tag function (#1811)
- Fix/hide maps v1 (#1803)
- Fixed mass edit table related row delete issues (#1800)
- Improvements on timezone (#1783)
- Support timezone typo change

## [v1.0.0-rc.4](https://github.com/NubeIO/rubix-ce/tree/v1.0.0-rc.4) (2024-04-03)

- Remove ROS dependencies (#1782)
- Wires folder node issue v1 (#1781)
- Add disable_periodic_rewrite node schema for flow point (#1785)

## [v1.0.0-rc.3](https://github.com/NubeIO/rubix-ce/tree/v1.0.0-rc.3) (2024-03-25)

- Fix: correct error message for ROS not installed scenario (#1773)
- Fix link builder v1 (#1775)
- Fix: template network install when there are no lorawan network present (#1769)

## [v1.0.0-rc.2](https://github.com/NubeIO/rubix-ce/tree/v1.0.0-rc.2) (2024-03-12)

- Add CC & BCC in email (#1763)
- Fix: module install from windows (#1765)

## [v1.0.0-rc.1](https://github.com/NubeIO/rubix-ce/tree/v1.0.0-rc.1) (2024-03-01)

- Templates update v1 (#1733)
- Add --server flag (#1732)
- Remove BACnet device discover duplicates (#1749)
- History quick time select v1 (#1750)
- Naming update v1 (#1748)
- Hide plugin page for none admin users (#1738)
- Add minimum rubix-os version support (#1741)
- Fix: dark mode context menu styling issue (#1756)
- Virtualized mapping tables (#1751)
- Updated bacnetmaster module name (#1759)

## [v0.3.3](https://github.com/NubeIO/rubix-ce/tree/v0.3.3) (2024-02-26)

- Merge pull request #1699 from NubeIO/table-refresh-fix-v1
- Add validation on EdgeBiosRubixOsOnEdgeInstall (#1704)
- Add type to RubixConnection and improvements on supervisor type (#1714)
- Merge pull request #1708 from NubeIO/improvement/get-repo-versions
- Fix: delete database for rubix-edge-wires (#1711)
- Merge pull request #1716 from NubeIO/1641-right-click-menu-off-bottom-of-screen
- Remove cleaning of entity name before dispatching it to server (#1720)
- Merge pull request #1710 from NubeIO/wires-drag-selection-fix-v1
- updated network wizard to work with modules (#1717)
- Merge pull request #1687 from NubeIO/update-node-settings-v1
- Import mismatch fix v1 (#1723)
- Fix: ros installation on edge ros is in stopped condition (#1729)
- Fix select version not working on Install Rubix OS (#1724)
- Fix ros restart timeout issues (#1730)
- Backup import error fix v1 (#1727)
- Commented network log tab (#1731)
- Hide tabs (#1744)
- Display points values as per the point's decimal value (#1745)

## [v0.3.2](https://github.com/NubeIO/rubix-ce/tree/v0.3.2) (2024-01-30)

- Merge pull request #1677 from NubeIO/virtualise-mass-edit-table-v1
- Merge pull request #1664 from NubeIO/batch-editor-update-v1
- Fix: windows icon on build (#1695)
- Merge pull request #1696 from NubeIO/JSON-import-styling-update-v1
- Fix: temp fix to show configure OpenVPN (#1700)

## [v0.3.1](https://github.com/NubeIO/rubix-ce/tree/v0.3.1) (2024-01-23)

- Fix: BACnet read API call (#1691)
- Fix UI overflowing (#1689)
- Refactoring sidebar supervisor menu and its refresh state logic (#1688)
- Fix schedules issues and improvements (#1690)
- Add support for text bases status on Widget Lock (#1692)

## [v0.3.0](https://github.com/NubeIO/rubix-ce/tree/v0.3.0) (2024-01-17)

- Support model movement change
- Upgrade ROS and its dependencies
- Support module schema API change
- Support module-core-rql API changes
- Add navigate menu feature
- Add focused mode feature
- Fix bacnet object #1625
- Column rearrange bug fix & removed unused code #1627
- Added API for write priority null #1629
- Priority array individual write v1 #1631
- Update readme for private repo dependencies download #1632
- Upgrade/module migration #1638
- Step connection style in wires v1 #1639
- Fixed CSV bulk update bug #1640
- Fix on supervisor switch view hides is not working in focused mode (#1655)
- Upgrade models & ROS versions (#1657)
- Supervisor menu column right click actions (#1656)
- Make dto and datatype changes (#1659)
- Sidebar menu items right clicks (#1658)
- Fix sidebar views are not refreshing (#1662)
- Correct locations/groups/hosts click context (#1663)
- Update sidebar menu items styling (#1665)
- Fix issue with creating subsequent hosts with default values (#1671)
- Added option to enable live mode for widget preview (#1670)
- Enable/Disable supervisor from the sidebar (#1667)
- Add additional context menu items of supervisors in sidebar menu (#1675)
- Make modules work same as plugins (#1679)
- Skip system plugin upload (#1683)
- Prerequisite:
    - rubix-os >= v0.3.0

## [v0.2.1](https://github.com/NubeIO/rubix-ce/tree/v0.2.1) (2023-12-06)

- Redo bacnet points discovery
- Fix crash on bulk update

## [v0.2.0](https://github.com/NubeIO/rubix-ce/tree/v0.2.0) (2023-12-05)

- Support API endpoint changes
- Improvement on the RQL editor layout
- Added template page
- Resize sidebar width by dragging
- Optimise table load time
- Updated Network, Device, & Points table context menu
- Give bulk action feature in location & group level
- Updated transaction & BACnet point discovery modal
- Prerequisite:
    - rubix-os >= v0.2.0

## [v0.1.5](https://github.com/NubeIO/rubix-ce/tree/v0.1.5) (2023-11-23)

- Upgrade nubeio-rubix-lib-models-go & misc changes
- Added template page
- Refactored RQL editor layout code
- Use Nube logo as the fallback image
- Misc bug fixes
- Prerequisite:
    - rubix-os >= v0.1.0

## [v0.1.4](https://github.com/NubeIO/rubix-ce/tree/v0.1.4) (2023-11-21)

- Fixed flow net & BACnet node input link issue
- Prerequisite:
    - rubix-os >= v0.0.90

## [v0.1.3](https://github.com/NubeIO/rubix-ce/tree/v0.1.3) (2023-11-20)

- Added ROS nodes in wires & made it so remote flow-networks will work
- Added copy to clipboard for networks/devices/points
- Let user select version on upgrade app
- Misc bug fixes
- Prerequisite:
    - rubix-os >= v0.0.90

## [v0.1.2](https://github.com/NubeIO/rubix-ce/tree/v0.1.2) (2023-11-13)

- ROS & Apps restart schedulers
- Email Dashboard
- Prerequisite:
    - rubix-os >= v0.0.88

## [v0.1.1](https://github.com/NubeIO/rubix-ce/tree/v0.1.1) (2023-10-24)

- Addition of pagination feature in networks, devices, & points page
- Tags improvement in network, device & point update
- Prerequisite:
    - rubix-os >= v0.0.73

## [v0.1.0](https://github.com/NubeIO/rubix-ce/tree/v0.1.0) (2023-10-12)

- First release
