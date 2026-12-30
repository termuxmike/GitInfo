# Email privacy

1. GitHub > Settings > Emails.
2. Turn on **Keep my email addresses private**.
3. Turn on **Block command line pushes that expose my email**.
4. Copy your `noreply` address.
5. Tell Git to use it:

        git config --global user.email "YOUR_NOREPLY_ADDRESS"

Check the last commit:

    git log -1 --format='%ae / %ce'

Both should be noreply addresses (or GitHub's own). Older commits keep whatever email they were made with.
