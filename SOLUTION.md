# Byte Golf solution

Read all of stdin as text, reverse each line in place with a regex
replace over `.*`, and write the result to stdout. Line order and the
trailing newline are preserved because only line contents are reversed.
Unicode is handled by spreading each line into code points before
reversing. Final program is 95 bytes in main.ts.
