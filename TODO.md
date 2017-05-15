- [ ] `minstructor`: enable verbose output file name; mention in `man` page why it is beneficial to have a verbose all information including output of your application
- [ ] `mcollector` enable piping. E.g. `cat out0.txt out1.txt | mcollector -k ...` or `mcollector -k ... < out0.txt < out1.txt`
- [ ] add E-Mail and github repo link on man pages
- [ ] `minstructor` with slurm backend reasonable Jobname support
- [ ] add autocompletion for shell
- [ ] output like

```
Report:
  - foo = 4
  - bar = 5
```

results in the column `Report` being created while collecting the data. This is not intended.

- [ ] asking for confirmation with the `-i` and `-o` flag does not work for the mcollector.