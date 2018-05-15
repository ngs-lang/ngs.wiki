# Exploration Commands 

Get a list of all instannces in a default region

    ngs -pl '``aws ec2 describe-instances``.map(F(i) [i.InstanceId, i.get("Tags", {}).get("role", "-") ])'


