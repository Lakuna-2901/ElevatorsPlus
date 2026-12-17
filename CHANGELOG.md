# Changelog

## 2.1.1-lakuna.1 (2026-12-17)
- Port to Paper 1.21.1 / Java 21 (api-version '1.21')
- Shade SKLibrary 1.7.0 (GPL-3.0) + ORMLite/JSoup + commons-lang 2.6
  (relocated); separate SKLibrary plugin no longer required
- ItemFlag.HIDE_POTION_EFFECTS -> HIDE_ADDITIONAL_TOOLTIP
- Enchantment.ARROW_DAMAGE -> Enchantment.POWER
- Fix reversed SQLite/MySQL JdbcConnectionSource arguments;
  MySQL driver class updated to com.mysql.cj.jdbc.Driver
- Bundle LICENSE (GPL-3.0) in jar
