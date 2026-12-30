Here the main code witout the magisk implementation :
Your phone need to be rooted...

#!/system/bin/sh

# Disable IPv6 on all interfaces using wildcard
disable_ipv6_all() {
    # Disable global IPv6
    sysctl -w net.ipv6.conf.all.disable_ipv6=1
    sysctl -w net.ipv6.conf.default.disable_ipv6=1

    # Loop through every interface directory
    for iface in /proc/sys/net/ipv6/conf/*; do
        echo 1 > "$iface/disable_ipv6"
        echo 0 > "$iface/accept_ra"
        echo 0 > "$iface/autoconf"
        echo 0 > "$iface/accept_redirects"
        echo 0 > "$iface/accept_source_route"
    done
}

# Initial run
disable_ipv6_all

# Re-check
while true; do
    disable_ipv6_all
    sleep 10
done
