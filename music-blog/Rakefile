require 'fileutils'
require 'tmpdir'

desc "Build and deploy Jekyll site to gh-pages branch"
task :deploy do
  # Configuration
  deploy_branch = 'gh-pages'
  deploy_dir    = '_site'
  repo_url      = `git config --get remote.origin.url`.strip

  puts "## Cleaning up old builds..."
  FileUtils.rm_rf(deploy_dir)

  puts "## Building Jekyll site..."
  system("JEKYLL_ENV=production bundle exec jekyll build") or abort("Jekyll build failed")

  # Create a temporary directory to clone the deployment branch
  Dir.mktmpdir do |tmp_dir|
    puts "## Cloning repository for deployment..."
    system("git clone --branch #{deploy_branch} #{repo_url} #{tmp_dir}") rescue nil
    
    # If the gh-pages branch doesn't exist yet, initialize it cleanly
    unless Dir.exist?(tmp_dir) && File.exist?("#{tmp_dir}/.git")
      puts "## Branch '#{deploy_branch}' not found. Creating a fresh tracking branch..."
      system("git clone #{repo_url} #{tmp_dir}")
      Dir.chdir(tmp_dir) do
        system("git checkout --orphan #{deploy_branch}")
        system("git rm -rf .")
      end
    end

    # Sync compiled Jekyll files into the branch clone tracking directory
    puts "## Syncing artifacts..."
    # Copy compiled site files over, keeping the hidden .git directory intact
    FileUtils.cp_r(Dir.glob("#{deploy_dir}/*"), tmp_dir)
    if File.exist?("#{deploy_dir}/.nojekyll")
      FileUtils.cp("#{deploy_dir}/.nojekyll", tmp_dir)
    else
      FileUtils.touch("#{tmp_dir}/.nojekyll") # Forces GitHub Pages to skip default parsing
    end

    # Commit and push from inside the temporary workspace
    Dir.chdir(tmp_dir) do
      system("git add -A")
      if `git status --porcelain`.strip.empty?
        puts "## No changes detected. Skipping push."
      else
        puts "## Committing and pushing updates..."
        system("git commit -m 'Deploy site updates via Rakefile at #{Time.now.utc}'")
        system("git push origin #{deploy_branch}")
      end
    end
  end

  puts "## Deployment completed successfully!"
end

