
https://gardener.cloud/docs/gardenctl-v2/


0. Prerequisites: 
	1. Assuming `kubectl` and `kubelogin`
1. brew installs
	1. brew install gardener/tap/gardenctl-v2
	2. brew install gardener/tap/gardenlogin
2. Download the kubeconf and append to your .kube/config file
	![[Pasted image 20260404165920.png|661]]
	it is possible to have to remove `- --oidc-pkce-method=S256` argument from the kubeconf
3. Run `gardenctl config set-garden sap-landscape-canary --kubeconfig $KUBECONFIG`
4. Configure the Shell session:
	1. add `[ -n "$GCTL_SESSION_ID" ] || [ -n "$TERM_SESSION_ID" ] || export GCTL_SESSION_ID=$(uuidgen)` to  ~/.zshrc 
	2. `source ~/.zshrc` to source it
	3. confirm by running `echo $GCTL_SESSION_ID`
5. kubectx to the gardener cluster
6. target the cluster 
   ![[Pasted image 20260404170625.png|669]]
   Should see something like:
   ![[Pasted image 20260404171353.png]]
7. Configure KUBECONFIG for Shoot Clusters
	   note: it is for the current shell only
	   eval "$(gardenctl kubectl-env bash)"
8. kubectl freely!
   ![[Pasted image 20260404171717.png]]
9. Optional:
   add to .zshrc `grd() {  
				`eval "$(gardenctl kubectl-env bash)" ` 
				`}`

10. To open in a new shell:
	1. step 4 (if not in zshrc)
	2. step 7
	3. step 9 (if not in zshrc)
11. confirm you have admin access
    `kubectl auth can-i '*' '*' --all-namespaces`
    ![[Pasted image 20260404221406.png]]