First import database from geonames.org

ALTER TABLE `admin1CodesAscii`

ADD `country` char(2) COLLATE 'ascii_general_ci' NOT NULL FIRST,
ADD `admin1` char(12) COLLATE 'ascii_general_ci' NOT NULL AFTER `country`;

CREATE FUNCTION SPLIT_STRING(str VARCHAR(255), delim VARCHAR(12), pos INT)
RETURNS VARCHAR(255)
RETURN REPLACE(SUBSTRING(SUBSTRING_INDEX(str, delim, pos),
       CHAR_LENGTH(SUBSTRING_INDEX(str, delim, pos-1)) + 1),
       delim, '');
       
       
UPDATE admin1CodesAscii SET 
country = SPLIT_STRING(code, '.', 1),
admin1 = SPLIT_STRING(code, '.', 2);