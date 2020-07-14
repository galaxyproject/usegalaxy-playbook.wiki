1. Get Job ID from UI. Click on the 'i' button, and write down the 'Job API ID'.
2. Log in to galaxy07 via 'ssh -A g2test@galaxy07.tacc.utexas.edu'
3. Run 'helper -d JobId'. JobId is the 'Job API ID' from step 1. Write down the decoded job id and logout.
4. Log in to galaxy07 via 'ssh -A kxk302@galaxy07.tacc.utexas.edu'. Use your userid instead of kxk302.
5. Add the following to your ~/.bashrc: 'export PGDATABASE=galaxy_test'. Run 'source ~/.bashrc' so the current shell sees the exported value.
6. Run 'gxadmin query job-info id', where id is the decoded job id from step 3. Write down the 'handler' field.
7. View the log via 'grep -rn id /srv/galaxy/main/log/handler1.log'. id is the decoded job id from step 3. grep handler1.log if the handler field in step 6 was 'test_handler1'