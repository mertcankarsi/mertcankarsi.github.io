---
title: "Sorting and deduplicating a work file with JCL"
date: 2026-04-23 12:00:00 +0300
category: mainframe
tags: mainframe jcl dfsort icetool
---
You have a work file full of records in no particular order, some of them repeated. You want it sorted, with the duplicates gone. On z/OS you don't need a COBOL program for that. The sort utility does it in a few lines.

The examples below use DFSORT and its ICETOOL utility.

## The input

A fixed-length file (`RECFM=FB`, `LRECL=80`). Customer number in columns 1-6, date in 8-15, city from 17:

```
000103 20260411 IZMIR
000101 20260402 ANKARA
000102 20260405 BURSA
000101 20260415 ISTANBUL
000103 20260411 IZMIR
000101 20260402 ANKARA
```

## Just sort it

```
//SORTWORK JOB (ACCT),'SORT WORK FILE',CLASS=A,MSGCLASS=X,
//             NOTIFY=&SYSUID
//STEP010  EXEC PGM=SORT
//SYSOUT   DD SYSOUT=*
//SORTIN   DD DISP=SHR,DSN=MY.WORK.FILE
//SORTOUT  DD DSN=MY.WORK.SORTED,
//            DISP=(NEW,CATLG,DELETE),
//            UNIT=SYSDA,SPACE=(CYL,(5,5),RLSE)
//SYSIN    DD *
  SORT FIELDS=(1,6,CH,A,8,8,CH,A)
/*
```

Each sort key has four parts: start position, length, format and order. So `1,6,CH,A` means "start at column 1, take 6 bytes, treat them as characters, ascending". Use `D` for descending. Here the file is sorted by customer, then by date.

The format matters. Use `PD` for packed decimal (COMP-3), `ZD` for zoned decimal and `BI` for unsigned binary. Sorting a packed field as `CH` can give you the wrong order.

Don't point `SORTIN` and `SORTOUT` at the same data set. If the step fails halfway, you can lose your input.

## One record per key

Sort on the customer number only, and tell the sort to drop the repeats. Replace the `SYSIN` statements with:

```
  OPTION EQUALS
  SORT FIELDS=(1,6,CH,A)
  SUM FIELDS=NONE
```

`SUM FIELDS=NONE` keeps one record for each distinct sort key and drops the rest:

```
000101 20260402 ANKARA
000102 20260405 BURSA
000103 20260411 IZMIR
```

"Duplicate" here means **the same sort key**, not the same record. The Istanbul record was different, and it is gone anyway.

`OPTION EQUALS` keeps records with equal keys in their input order, so the first one survives. Without it, don't count on which one you get.

## Only drop identical records

If you want to remove a record only when all of it is repeated, make the whole record the key:

```
  SORT FIELDS=(1,80,CH,A)
  SUM FIELDS=NONE
```

Now both customer 101 records stay:

```
000101 20260402 ANKARA
000101 20260415 ISTANBUL
000102 20260405 BURSA
000103 20260411 IZMIR
```

## Keep the latest, and save what you dropped

A more common request is "give me the latest record for each customer". ICETOOL's `SELECT` operator does this, and it can also write the dropped records to another file:

```
//STEP020  EXEC PGM=ICETOOL
//TOOLMSG  DD SYSOUT=*
//DFSMSG   DD SYSOUT=*
//IN       DD DISP=SHR,DSN=MY.WORK.FILE
//OUT      DD DSN=MY.WORK.LATEST,
//            DISP=(NEW,CATLG,DELETE),
//            UNIT=SYSDA,SPACE=(CYL,(5,5),RLSE)
//DUPS     DD DSN=MY.WORK.DROPPED,
//            DISP=(NEW,CATLG,DELETE),
//            UNIT=SYSDA,SPACE=(CYL,(5,5),RLSE)
//TOOLIN   DD *
  SELECT FROM(IN) TO(OUT) ON(1,6,CH) FIRST DISCARD(DUPS) USING(CTL1)
/*
//CTL1CNTL DD *
  SORT FIELDS=(1,6,CH,A,8,8,CH,D)
/*
```

The records are sorted by customer, newest date first, and `FIRST` takes the top one of each group. `OUT` gets:

```
000101 20260415 ISTANBUL
000102 20260405 BURSA
000103 20260411 IZMIR
```

The other three records go to `DUPS`.

Replace `FIRST` to ask a different question:

- `ALLDUPS`: every record whose key appears more than once
- `NODUPS`: only records whose key appears exactly once
- `LAST`: the last record of each group

Running `ALLDUPS` first is a good way to look at your duplicates before you delete anything.

## Things to watch for

- **Variable-length files.** In `VB` files the first 4 bytes are the record descriptor word, so your data starts at position 5. Column 1 becomes 5.
- **XSUM.** You may see `SUM FIELDS=NONE,XSUM` in old jobs. It writes the dropped records to `SORTXSUM`, but it is a Syncsort feature. With DFSORT, use `SELECT` with `DISCARD` as above.
- **Sort work space.** `SORTWKnn` DD statements are the sort's own scratch space, not your data. DFSORT can usually allocate them itself, so you often don't need to code them.
- **Check the counts.** The messages in `SYSOUT` (or `DFSMSG` for ICETOOL) show how many records went in and out. If the difference surprises you, check the key first.
