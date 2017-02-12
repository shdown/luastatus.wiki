````lua
function os.execute(command)
    if not command then
        return true
    end
    local r = luastatus.rc{'/bin/sh', '-c', command}
    if r < 128 then
        return r == 0 or nil, 'exit', r
    else
        return nil, 'signal', r - 128
    end
end
````