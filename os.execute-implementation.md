Luastatus prohibits `os.execute` as not thread-safe. If you, in some reason, need it, here is one:
````lua
-- emulates Lua's os.execute for POSIX
function os.execute(command)
    if not command then
        -- "If some condition exists that is not under the control of this application and that
        -- would cause any system() call to fail, that system has been rendered non-conforming [to
        -- POSIX]." -- POSIX on system().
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